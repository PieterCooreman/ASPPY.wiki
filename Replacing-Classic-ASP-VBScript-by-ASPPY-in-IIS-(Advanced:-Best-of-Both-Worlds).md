## What It Does

This `web.config` gives you the best of both worlds: **ASPPY handles all dynamic requests** — `.asp` pages and extensionless/MVC-style routes alike — while **IIS handles static files** (HTML, CSS, JS, images, fonts, etc.) directly, at full IIS speed.

Instead of trying to list every URL pattern that *should* go to ASPPY, this setup lists the file extensions that should **stay with IIS**, and sends everything else — including bare directory requests, extensionless routes like `/login` or `/dashboard`, and `.asp` pages — to ASPPY. This inversion matters: an earlier version of this guide only forwarded `.asp$` and trailing-slash (`/$`) requests, which silently 404'd on any extensionless route that didn't end in a slash. Most modern ASPPY apps (MVC-style routing, REST-ish paths) rely heavily on exactly that pattern, so that version is not recommended — use the config below instead.

---

## The `web.config`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>

    <httpErrors existingResponse="PassThrough" />

    <handlers>
      <clear />
      <add name="StaticFile" path="*" verb="*" modules="StaticFileModule,DefaultDocumentModule,DirectoryListingModule" resourceType="Either" requireAccess="Read" />
    </handlers>

    <rewrite>
      <rules>

        <rule name="StaticPassThrough" stopProcessing="true">
          <match url="^.*\.(css|js|mjs|json|png|jpe?g|gif|svg|webp|avif|ico|bmp|woff2?|ttf|eot|otf|map|pdf|zip|rar|7z|mp4|webm|mp3|wav|txt|xml|csv|docx?|xlsx?|pptx?)$" />
          <action type="None" />
        </rule>

        <rule name="ReverseProxyToASPPY" stopProcessing="true">
          <match url="(.*)" />
          <action type="Rewrite" url="http://localhost:8080/{R:1}" />
        </rule>

      </rules>
    </rewrite>

  </system.webServer>
</configuration>
```

Replace `localhost:8080` with wherever your ASPPY instance is actually listening.

---

## Line-by-Line Explanation

### `<handlers><clear /><add ... /></handlers>`

`<clear />` removes **every** inherited IIS handler mapping — including the native Classic ASP handler (`ASP.dll`), ASP.NET, CGI, and anything else — and replaces the list with just static-file handling. This means IIS is structurally incapable of executing a `.asp` file itself. Even if a request somehow slipped past the rewrite rules below, IIS can't fall back to its own ASP engine and produce a confusing native-engine error (e.g. `ASP 0131 Disallowed Parent Path`, which fires because IIS's built-in engine disables parent-path includes by default — a different security model than ASPPY's). It would just 404 or serve a static file, which is a much safer failure mode.

> **Note:** if this site also needs to run something IIS-native (`.aspx`, `.php`, etc.), don't use `<clear />` this bluntly — you'd need to keep or re-add the relevant handler for that file type.

### `<httpErrors existingResponse="PassThrough" />`

Prevents IIS from replacing ASPPY's error responses with its own generic error pages. Whatever ASPPY returns — including custom 404 or 500 pages — reaches the browser unmodified.

### `StaticPassThrough` rule

Matches common static file extensions and takes `action type="None"` — meaning "don't rewrite this, let IIS's normal static file handling take over." These requests never reach ASPPY at all; IIS serves them directly, with kernel-mode caching where applicable. Extend this extension list if your sites serve file types not already listed (e.g. `.wasm`) — anything missing from the list will still work, it'll just get proxied to ASPPY unnecessarily instead of served as a static file.

### `ReverseProxyToASPPY` rule

Matches everything else — `(.*)`  with no exceptions or negation — and forwards it to ASPPY, preserving the path via `{R:1}`.

> **Why not a single negated rule?** An earlier version of this pattern tried to do this in one rule using `negate="true"` on the static-extensions match. That doesn't work: `{R:0}`/`{R:1}` back-references are only populated when the match pattern *positively* matches and captures groups. On a negated match, there's nothing to capture, so `{R:1}` resolves to an empty string — every non-static request gets rewritten to `http://localhost:8080/` with no path at all, regardless of what was actually requested. This is a silent failure: no error, just every dynamic route serving your home page. Two separate rules (pass-through, then unconditional catch-all) sidesteps this entirely, because the second rule's `(.*)` always matches and always captures correctly.

### `stopProcessing="true"`

On both rules — once one fires, no further rewrite rules are evaluated, preventing conflicts if you add more rules later (e.g. HTTPS/non-www redirects, which should go *above* both of these rules).

---

## Traffic Flow

```
Browser → IIS :80/:443
             │
             ├─ Static extension (.css, .js, .png, ...) → IIS (direct, cached)
             └─ Everything else (.asp, /login, /, /dashboard, ...) → ASPPY :8080 → response → browser
```

---

## Comparison Table

|                                       | Easy Way            | Advanced (This Setup)     |
| ------------------------------------- | -------------------- | -------------------------- |
| `.asp` requests                       | ASPPY                 | ASPPY                       |
| Extensionless routes (`/login`, etc.) | ASPPY                 | **ASPPY** *(correct)*       |
| Bare `/` directory requests           | ASPPY                 | ASPPY                       |
| Static files (HTML, CSS, JS, images)  | ASPPY                 | **IIS (direct, cached)**    |
| ASPPY handles non-ASP file types      | Yes                   | No                          |
| Site survives ASPPY downtime          | No                    | No *(dynamic routes still depend on ASPPY; only static assets keep working)* |
| Static file performance               | Python HTTP server    | **IIS kernel-mode cache**   |
| Recommended for MVC/extensionless-route apps | Yes (safe default) | **Yes (with static offload)** |
| Configuration complexity              | Minimal               | Low                         |

The Easy Way setup remains a perfectly good starting point — it's simpler and can't misroute a request, since literally everything goes to ASPPY. Move to this Advanced setup once you want IIS to take static-file load off the Python process.

---

## Requirements

### 1. URL Rewrite Module *(required)*

Provides the `<rewrite>` configuration section. Without it, IIS throws a 500 error on startup.

- Download: [IIS URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)

### 2. Application Request Routing — ARR *(required)*

Enables IIS to proxy HTTP requests to ASPPY.

- Download: [IIS Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing)

> **Important:** After installing ARR, enable the proxy at the **server level** in IIS Manager:
> *IIS Manager → Server node → Application Request Routing Cache → Server Proxy Settings → Enable proxy → Apply*
> This is a one-time step per server. Without it, the rewrite action targeting `http://localhost:{port}` will silently fail.

### 3. ASPPY running and listening *(required)*

ASPPY must be running and listening on the port configured in your `web.config`. If ASPPY is not running, all dynamic requests return a **502 Bad Gateway**. Static files continue to work normally, since IIS serves those directly without touching ASPPY.
