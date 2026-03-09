A complete CRUD application in one `index.asp` file — React frontend, ASPPY backend, SQLite database.

[Download here](https://quickersite.com/userfiles/react.zip).

---

## Architecture

```
┌─────────────┐         ┌──────────────────┐         ┌──────────┐
│   Browser   │  fetch   │    index.asp     │  SQL     │  SQLite  │
│   React 18  │ ──────→  │  ?action=list    │ ──────→  │  app.db  │
│             │ ←──────  │  ?action=save    │ ←──────  │          │
│             │   JSON   │  ?action=delete  │  rows    │          │
└─────────────┘         │  ?action=setup   │         └──────────┘
                        │                  │
                        │  (no action)     │
                        │  → serves HTML   │
                        └──────────────────┘
```

One file serves two roles depending on the `?action=` querystring:

- **With action** → JSON API (sets `Response.ContentType = "application/json"`, writes JSON, calls `Response.End`)
- **Without action** → the ASP code falls through to the HTML block, which contains the full React app

---

## The Complete Source

### 1. Server-side: API endpoints

The top of `index.asp` handles four actions. Each opens a SQLite connection, does its work, writes JSON, and exits.

```vb
<%
Response.Buffer = True

Dim action
action = Request.QueryString.Item("action")

' ==========================================
' LIST — return all notes as JSON array
' ==========================================
If action = "list" Then
    Response.ContentType = "application/json"

    Dim conn, rs, arr(), i
    Set conn = Server.CreateObject("ADODB.Connection")
    conn.Open "Provider=SQLite;Data Source=" & Server.MapPath("data/app.db") & ";"
    Set rs = conn.Execute("SELECT * FROM notes ORDER BY id DESC")

    i = 0
    Do While Not rs.EOF
        ReDim Preserve arr(i)
        Dim row
        Set row = Server.CreateObject("Scripting.Dictionary")
        row.Add "id",    CInt(rs("id") & "")
        row.Add "title", rs("title") & ""
        row.Add "body",  rs("body") & ""
        row.Add "done",  CInt(rs("done") & "")
        Set arr(i) = row
        i = i + 1
        rs.MoveNext
    Loop

    rs.Close : conn.Close

    If i = 0 Then
        Response.Write "[]"
    Else
        Response.Write ASPPY.JSON.Encode(arr)
    End If
    Response.End
End If
%>
```

#### Why `ASPPY.JSON.Encode` matters

You might be tempted to build JSON by hand with string concatenation:

```vb
' BROKEN — do not do this
out = "{""title"":""" & rs("title") & """}"
```

This breaks the moment your data contains **newlines**, **backslashes**, **tabs**, or **quotes**. The browser receives invalid JSON, `JSON.parse` fails silently, and your app hangs.

`ASPPY.JSON.Encode` handles all escaping correctly. It accepts:

- `Scripting.Dictionary` → JSON object
- VBScript `Array()` → JSON array
- Strings, numbers, booleans, Null → corresponding JSON types

Nested structures work too — an array of dictionaries becomes a JSON array of objects.

### 2. Save, Delete, Setup

The other actions follow the same pattern: read `Request.Form`, execute SQL, return `{"ok":true}`.

```vb
' SAVE — create or update
If action = "save" Then
    Response.ContentType = "application/json"

    Dim sTitle, sBody, sDone, sId
    sTitle = Request.Form.Item("title")
    sBody  = Request.Form.Item("body")
    sDone  = Request.Form.Item("done")
    sId    = Request.Form.Item("id")

    ' ... open connection, INSERT or UPDATE, close ...

    Response.Write "{""ok"":true}"
    Response.End
End If
```

The **setup** action creates the table and inserts three sample rows including UTF-8 content (accents, em-dashes, euro signs, emoji).

### 3. Client-side: React

When no `?action=` is present, the ASP code falls through and the server sends HTML. React 18, ReactDOM, and Babel are loaded from CDN. The entire app is a single `<script type="text/babel">` block.

```js
// One helper for all API calls
const api = (action, body) => {
    const opts = body
        ? { method: 'POST',
            headers: {'Content-Type':'application/x-www-form-urlencoded'},
            body: new URLSearchParams(body) }
        : {};
    return fetch('/?action=' + action, opts).then(r => r.json());
};

// Usage in components:
api('list')                         // GET  → returns array of notes
api('save',   { title, body })      // POST → creates a note
api('save',   { id, title, body })  // POST → updates a note
api('delete', { id })               // POST → deletes a note
```

The React app uses `URLSearchParams` to send form data. This is important — `URLSearchParams` encodes UTF-8 correctly, so Greek, Chinese, emoji, and accented characters all survive the round-trip.

---

## Why This Works Well in ASPPY

### 1. UTF-8 by default

Classic ASP defaulted to Windows-1252. ASPPY is UTF-8 throughout — database, request parsing, response output. The seed data includes `Café`, `Één`, `€`, `—`, and `🎉`, all stored and served without any encoding configuration.

### 2. `ASPPY.JSON.Encode`

Classic ASP had **no JSON support**. JSON didn't exist when ASP 3.0 shipped in 1999. You had to build JSON strings by hand or install third-party COM components. ASPPY provides `ASPPY.JSON.Encode` and `ASPPY.JSON.Decode` as built-in functions that correctly handle all escaping, type mapping, and nested structures.

### 3. SQLite via ADODB

Classic ASP required Microsoft Access (Jet) or SQL Server. ASPPY maps the familiar `ADODB.Connection` / `ADODB.Recordset` API onto SQLite — zero setup, no server, just a file.

### 4. Single file is practical, not a hack

Because ASPPY handles routing through `Request.QueryString`, content-type switching through `Response.ContentType`, and early exit through `Response.End`, a single file can cleanly serve both JSON and HTML. The API section runs and exits before any HTML is sent.

### 5. No build step

React is loaded from CDN. Babel compiles JSX in the browser. For a production app you'd use a build tool, but for prototyping and internal tools, this zero-config approach is immediate.

---

## Request Flow

| Browser does | URL | ASPPY does | Returns |
|---|---|---|---|
| Page load | `/` | No action → falls through to HTML | React SPA |
| `fetch` on mount | `/?action=list` | Query SQLite, build array of Dictionaries, `ASPPY.JSON.Encode` | `[{id,title,body,done},...]` |
| Submit form | `POST /?action=save` | Read `Request.Form`, INSERT | `{"ok":true}` |
| Click checkbox | `POST /?action=save` | Read `Request.Form`, UPDATE done flag | `{"ok":true}` |
| Click delete | `POST /?action=delete` | Read `Request.Form`, DELETE | `{"ok":true}` |

---

## Files

| File | Purpose |
|---|---|
| `www/index.asp` | The entire application (193 lines) |
| `www/data/app.db` | SQLite database (created by `/?action=setup`) |