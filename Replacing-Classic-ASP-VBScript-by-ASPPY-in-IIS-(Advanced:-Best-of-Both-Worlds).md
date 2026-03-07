## What It Does

This `web.config` gives you the best of both worlds: **ASPPY handles all Classic ASP logic**, while **IIS handles everything else** — static files, PHP, ASPX, and bare directory requests that resolve to non-ASP default documents.

Only two categories of requests are forwarded to ASPPY on `localhost:8080`:

- URLs ending in `.asp` (explicit ASP page requests)
- URLs ending in `/` (bare directory requests, so ASPPY can apply its own default document logic)

Everything else is served by IIS natively, exactly as it would be on any standard IIS site.

---

## The `web.config`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <remove name="ASPClassic" />
      <add name="php-8.3.11" path="*.php" verb="*" modules="FastCgiModule"
           scriptProcessor="C:\Program Files\PHP\v8311blank\php-cgi.exe"
           resourceType="Either" requireAccess="Script" />
    </handlers>
    <httpErrors existingResponse="PassThrough" />
    <rewrite>
      <rules>
        <rule name="ReverseProxyToASPPY" stopProcessing="true">
          <match url=".*" />
          <conditions>
            <add input="{REQUEST_URI}" pattern="(\.asp$|/$)" ignoreCase="true" />
          </conditions>
          <action type="Rewrite" url="http://localhost:8080/{R:0}" />
        </rule>
      </rules>
    </rewrite>
  </system.webServer>
</configuration>
```

> **Note:** The PHP handler line is optional. Include it only if you have PHP installed and want IIS to run PHP pages. If you don't use PHP, remove the `<add name="php-8.3.11" .../>` line entirely. The `<remove name="ASPClassic" />` line is always required.

---

## Line-by-Line Explanation

### `<remove name="ASPClassic" />`

Removes the built-in Classic ASP handler from IIS. Without this, IIS would intercept `.asp` files itself — either executing them via the old VBScript engine (if Classic ASP is installed) or throwing an error — before URL Rewrite ever gets a chance to forward them to ASPPY. This line is the key that makes the whole setup work.

### `<add name="php-8.3.11" ... />` *(optional)*

Registers PHP as a FastCGI handler for `.php` files. IIS will execute PHP pages natively via `php-cgi.exe`, with full performance and no involvement from ASPPY. Adjust the `name` and `scriptProcessor` path to match your PHP installation.

### `<httpErrors existingResponse="PassThrough" />`

Prevents IIS from replacing ASPPY's error responses with its own generic error pages. Whatever ASPPY returns — including custom 404 or 500 pages — reaches the browser unmodified.

### `<match url=".*" />`

Matches every incoming URL. The actual filtering is done by the condition below, not the match pattern.

### `<add input="{REQUEST_URI}" pattern="(\.asp$|/$)" ignoreCase="true" />`

The heart of the setup. This condition matches only two URL patterns:

| Pattern | Example URLs | Handled by |
|---------|-------------|------------|
| `\.asp$` | `/default.asp`, `/shop/order.asp?id=42` | ASPPY |
| `/$` | `/`, `/shop/`, `/admin/` | ASPPY |
| *(anything else)* | `/style.css`, `/phpinfo.php`, `/page.aspx`, `/logo.png` | IIS |

The `/$` pattern is essential for **default documents**. When a browser requests `/` or `/subdir/`, IIS would normally resolve this to a physical file like `default.asp` — but since we removed the ASPClassic handler, IIS can no longer execute it. By catching all trailing-slash requests and forwarding them to ASPPY, we let ASPPY apply its own default document logic and serve the correct page. Without this, bare directory requests would return a 404.

### `stopProcessing="true"`

Once the rule fires, no further rewrite rules are evaluated. Prevents conflicts if you add additional rules later.

### `<action type="Rewrite" url="http://localhost:8080/{R:0}" />`

Forwards the matched request to ASPPY on `localhost:8080`, preserving the full original path and query string. The browser never sees port 8080 — the URL remains unchanged.

---

## Traffic Flow

```
Browser → IIS :80/:443
             │
             ├─ URL ends in .asp  → ASPPY :8080  → response → browser
             ├─ URL ends in /     → ASPPY :8080  → response → browser
             ├─ URL ends in .php  → PHP FastCGI  → response → browser
             ├─ URL ends in .aspx → ASP.NET      → response → browser
             └─ Static file       → IIS (direct) → response → browser
```

---

## Advantages Over the Easy Setup

The [Easy Way](Replacing-Classic-ASP-VBScript-by-ASPPY-in-IIS-(Easy-way)) forwards **every single request** to ASPPY — static files, images, CSS, JS, PHP, everything. This works, but it means your Python web server is doing work it was never designed for. This Advanced setup delegates that work back to IIS, where it belongs.

### 1. Static files served at full IIS speed

IIS is a mature, production-grade web server with kernel-level caching for static content. When a browser requests `style.css` or `logo.png`, IIS serves it directly from its cache — often without even touching the disk — at memory speed. ASPPY (a Python HTTP server) cannot compete with this for raw static file throughput. On a busy site with many images, CSS and JS files, this difference is significant.

### 2. IIS output caching for HTML

IIS has a powerful output cache that can cache the full HTTP response of any URL. In the Easy Way setup, IIS can't cache ASPPY's output because it doesn't process the response — it just proxies it. In this Advanced setup, static `.html` files served by IIS are automatically eligible for kernel-mode output caching. If you pre-render or generate static HTML files alongside your ASP pages, they will be served at maximum possible speed.

### 3. PHP runs natively via FastCGI

If your site has both Classic ASP and PHP pages, the Easy Way forces ASPPY to handle `.php` requests — which it will reject with a 403, since Python has no PHP runtime. In this setup, PHP is handled by IIS via FastCGI exactly as it would be on any standard IIS/PHP installation, with full performance and compatibility.

### 4. ASP.NET pages work without any changes

ASPX pages and ASP.NET handlers are processed by IIS's ASP.NET pipeline as normal. Mixed environments with both Classic ASP and ASP.NET pages work out of the box — ASPPY handles `.asp`, ASP.NET handles `.aspx`, and neither gets in the other's way.

### 5. ASPPY only does what it's designed to do

ASPPY is a Classic ASP/VBScript runtime. In the Easy Way, it is also forced to serve JPEGs, CSS files, fonts, and anything else a browser might request. This adds unnecessary load to the Python process and can cause issues with MIME types, caching headers, range requests, and other HTTP features that IIS handles correctly by default. In this Advanced setup, ASPPY receives only `.asp` requests and directory lookups — exactly what it was built for.

### 6. ASPPY downtime only affects ASP pages

In the Easy Way, if ASPPY is not running, the entire site goes down — every request returns a 502 Bad Gateway. In this Advanced setup, if ASPPY stops, only `.asp` pages are affected. Static files, PHP pages, and ASPX pages continue to work normally. This is a meaningful resilience improvement for mixed sites.

---

## Comparison Table

| | Easy Way | Advanced (This Setup) |
|-|----------|-----------------------|
| `.asp` requests | ASPPY | ASPPY |
| Bare `/` directory requests | ASPPY | ASPPY |
| Static files (HTML, CSS, JS, images) | ASPPY | **IIS (direct, cached)** |
| PHP pages | ASPPY (403 error) | **IIS FastCGI** |
| ASPX / ASP.NET pages | ASPPY | **IIS ASP.NET pipeline** |
| ASPPY handles non-ASP file types | Yes | No |
| Site survives ASPPY downtime | No | **Partially (non-ASP pages work)** |
| Static file performance | Python HTTP server | **IIS kernel-mode cache** |
| Recommended for mixed environments | No | **Yes** |
| Configuration complexity | Minimal | Low |

---

## Requirements

### 1. URL Rewrite Module *(required)*

Provides the `<rewrite>` configuration section. Without it, IIS throws a 500 error on startup.

* Download: [IIS URL Rewrite](https://www.iis.net/downloads/microsoft/url-rewrite)

### 2. Application Request Routing — ARR *(required)*

Enables IIS to proxy HTTP requests to ASPPY on port 8080.

* Download: [IIS Application Request Routing](https://www.iis.net/downloads/microsoft/application-request-routing)

> **Important:** After installing ARR, enable the proxy at the **server level** in IIS Manager:  
> *IIS Manager → Server node → Application Request Routing Cache → Server Proxy Settings → Enable proxy → Apply*  
> This is a one-time step per server. Without it, the rewrite action targeting `http://localhost:8080` will silently fail.

### 3. ASPPY running on port 8080 *(required)*

ASPPY must be running and listening on `localhost:8080`. If ASPPY is not running, `.asp` requests and directory requests return a **502 Bad Gateway**. All other requests continue to work normally.

### 4. PHP *(optional)*

Required only if you want IIS to serve `.php` files. Install PHP for IIS and adjust the `scriptProcessor` path in the handler to match your installation.

---

## Scope

This `web.config` only affects the **site it belongs to**. Enabling ARR proxy at the server level is a global capability switch, but the actual forwarding behaviour is controlled entirely by per-site rewrite rules. Other IIS websites on the same server are completely unaffected.
