## What It Does

This `web.config` sets up a **selective reverse proxy**: only requests for `.asp` files are forwarded to ASPPY on `localhost:8080`. Everything else — static files (HTML, CSS, JS, images), PHP pages, ASPX pages, and any other content — is served by IIS natively, exactly as it would without ASPPY in the picture.

This is the recommended setup when you are running a **mixed environment**: your site may have PHP or ASP.NET pages alongside Classic ASP pages, or you simply want IIS to continue serving static assets itself for better performance.

---

## The `web.config`

```xml
<configuration>
  <system.webServer>
    <httpErrors existingResponse="PassThrough" />
    <rewrite>
      <rules>
        <rule name="ReverseProxyToASPPY" stopProcessing="true">
          <match url="^(.+\.asp)(\?.*)?$" ignoreCase="true" />
          <conditions>
            <add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
          </conditions>
          <action type="Rewrite" url="http://localhost:8080/{R:0}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

---

## Line-by-Line Explanation

### `<httpErrors existingResponse="PassThrough" />`

Prevents IIS from replacing ASPPY's error responses (404, 500, etc.) with its own generic error pages. Whatever ASPPY returns is sent directly to the client, unmodified. For requests that do **not** match the rule (i.e. non-`.asp` files), IIS handles errors normally.

### `<match url="^(.+\.asp)(\?.*)?$" ignoreCase="true" />`

A regular expression that matches only URLs ending in `.asp`, with an optional query string. The `ignoreCase="true"` attribute ensures `.ASP`, `.Asp`, and `.asp` are all captured. Non-`.asp` URLs (`.html`, `.php`, `.aspx`, images, etc.) do **not** match and fall through to IIS.

| URL | Matches? |
|-----|----------|
| `/default.asp` | ✅ Yes → forwarded to ASPPY |
| `/shop/order.asp?id=42` | ✅ Yes → forwarded to ASPPY |
| `/style.css` | ❌ No → served by IIS |
| `/index.html` | ❌ No → served by IIS |
| `/page.aspx` | ❌ No → served by IIS |
| `/api/handler.php` | ❌ No → served by IIS |
| `/images/logo.png` | ❌ No → served by IIS |

### `<conditions>` block — `IsFile` check (negated)

```xml
<add input="{REQUEST_FILENAME}" matchType="IsFile" negate="true" />
```

This condition checks whether the requested `.asp` URL corresponds to an **actual file on disk** — and then **negates** that check. In other words, the proxy rule only fires if the file does **not** exist physically on disk.

> **Why?** This is a safety guard. If for any reason a literal `.asp` file exists on disk that IIS itself could serve (unlikely in a pure ASPPY setup, but possible during a migration), IIS will serve it directly rather than proxying to ASPPY. In practice, once ASPPY is your ASP runtime, you can remove this condition — but it is harmless to leave in.
>
> If you want **all** `.asp` requests to go to ASPPY regardless of whether a file exists on disk, simply remove the entire `<conditions>` block.

### `stopProcessing="true"`

Once this rule matches, IIS stops evaluating any further rewrite rules. Prevents rule conflicts if you add additional rewrite rules later (e.g. for PHP or HTTPS redirects).

### `<action type="Rewrite" url="http://localhost:8080/{R:0}" />`

Rewrites the matching `.asp` request to ASPPY on `localhost:8080`, preserving the full original path and query string via `{R:0}`.

| Incoming request | Forwarded to ASPPY |
|------------------|--------------------|
| `/default.asp` | `http://localhost:8080/default.asp` |
| `/shop/order.asp?id=42` | `http://localhost:8080/shop/order.asp?id=42` |
| `/admin/login.ASP` | `http://localhost:8080/admin/login.ASP` |

This is a **rewrite**, not a **redirect** — the URL in the browser does not change.

---

## Traffic Flow

```
                         ┌─────────────────────────────────────┐
Browser → IIS :80/:443   │  URL ends in .asp?                  │
                         │                                     │
                         │  YES → ASPPY on localhost:8080      │
                         │  NO  → IIS serves natively          │
                         └─────────────────────────────────────┘
```

Concretely:

```
/default.asp        → IIS → ASPPY :8080 → response → browser
/about.html         → IIS (direct)      → response → browser
/contact.php        → IIS → PHP handler → response → browser
/dashboard.aspx     → IIS → ASP.NET     → response → browser
/images/logo.png    → IIS (static)      → response → browser
```

---

## Requirements

The requirements are identical to the Easy Way setup. See [Replacing Classic ASP VBScript by ASPPY in IIS (Easy way)](Replacing-Classic-ASP-VBScript-by-ASPPY-in-IIS-(Easy-way)) for full installation details.

### 1. URL Rewrite Module *(required)*

Provides the `<rewrite>` configuration section. Without it, IIS throws a 500 error on startup.

* Download: [IIS URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)

### 2. Application Request Routing — ARR *(required)*

Enables IIS to forward HTTP requests over the network to ASPPY on port 8080.

* Download: [IIS Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing)

> **Important:** After installing ARR, enable the proxy at the **server level** in IIS Manager:  
> *IIS Manager → Server node → Application Request Routing Cache → Server Proxy Settings → Enable proxy → Apply*  
> This is a one-time step per server. Without it, the rewrite action targeting `http://localhost:8080` will silently fail with a 404.

### 3. ASPPY running on port 8080 *(required)*

ASPPY must be running and listening on `localhost:8080`. IIS returns a **502 Bad Gateway** for any `.asp` request if ASPPY is not running. Non-`.asp` requests are unaffected and continue to work normally.

---

## Comparison: Easy Way vs Advanced (ASP-only)

| | Easy Way | Advanced (ASP-only) |
|-|----------|---------------------|
| `.asp` requests | Forwarded to ASPPY | Forwarded to ASPPY |
| Static files (HTML, CSS, JS, images) | Forwarded to ASPPY | Served by IIS directly |
| PHP pages | Forwarded to ASPPY | Served by IIS/PHP handler |
| ASPX pages | Forwarded to ASPPY | Served by IIS/ASP.NET |
| ASPPY must handle all file types | Yes | No |
| Recommended for mixed environments | No | **Yes** |
| Performance for static assets | Lower (extra proxy hop) | Higher (IIS serves directly) |

---

## Scope

This `web.config` only affects the **site it belongs to**. Enabling ARR proxy at the server level is a global capability switch, but the actual forwarding behaviour is controlled entirely by per-site rewrite rules. Other IIS websites on the same server are completely unaffected.
