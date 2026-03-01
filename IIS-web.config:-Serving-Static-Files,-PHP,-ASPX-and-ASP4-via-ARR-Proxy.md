## Overview

This wiki explains a flexible IIS `web.config` setup that allows a single IIS site to simultaneously serve:

- **Static files** (HTML, CSS, JS, images, fonts, etc.) — handled natively by IIS
- **PHP files** — executed locally via FastCGI
- **ASPX files** — executed locally by the ASP.NET runtime
- **ASP4 files** (`.asp`) — proxied transparently to ASP4 running on port 8080

This is particularly useful when migrating legacy ASP4 applications, running multiple language stacks on one server, or keeping ASP4 isolated in its own process while IIS handles everything else.

---

## The Complete web.config

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>

    <handlers>
      <clear />
		<add name="php8" path="*.php" verb="*" modules="FastCgiModule" scriptProcessor="pathtophp\php-cgi.exe" resourceType="Either" requireAccess="Script" />
		<add name="PageHandlerFactory-Integrated-2.0" path="*.aspx" verb="*" type="System.Web.UI.PageHandlerFactory" preCondition="integratedMode,runtimeVersionv2.0" />
		<add name="PageHandlerFactory-Integrated-4.0" path="*.aspx" verb="*" type="System.Web.UI.PageHandlerFactory" preCondition="integratedMode,runtimeVersionv4.0" />
		<add name="StaticFile" path="*" verb="*" modules="StaticFileModule,DefaultDocumentModule,DirectoryListingModule" resourceType="Either" requireAccess="Read" />
	</handlers>

    <rewrite>
      <rules>
	  
		<rule name="Add trailing slash to directories" stopProcessing="true">
		  <match url="^(.*[^/])$" />
		  <conditions>
			<add input="{APPL_PHYSICAL_PATH}{R:1}" matchType="IsDirectory" />
		  </conditions>
		  <action type="Redirect" url="{R:1}/" redirectType="Permanent" />
		</rule>

        <rule name="Root to index.asp">
          <match url="^$" />
          <conditions>
            <add input="{APPL_PHYSICAL_PATH}index.asp" matchType="IsFile" />
          </conditions>
          <action type="Rewrite" url="index.asp" />
        </rule>

        <rule name="Root to default.asp">
          <match url="^$" />
          <conditions>
            <add input="{APPL_PHYSICAL_PATH}default.asp" matchType="IsFile" />
          </conditions>
          <action type="Rewrite" url="default.asp" />
        </rule>

        <rule name="Directory to index.asp">
		  <match url="^(.*?)/?$" />
		  <conditions>
			<add input="{R:1}" pattern=".+" />
			<add input="{R:1}" pattern="\.asp$" negate="true" />
			<add input="{APPL_PHYSICAL_PATH}{R:1}\index.asp" matchType="IsFile" />
		  </conditions>
		  <action type="Rewrite" url="{R:1}/index.asp" />
		</rule>
		<rule name="Directory to default.asp">
		  <match url="^(.*?)/?$" />
		  <conditions>
			<add input="{R:1}" pattern=".+" />
			<add input="{R:1}" pattern="\.asp$" negate="true" />
			<add input="{APPL_PHYSICAL_PATH}{R:1}\default.asp" matchType="IsFile" />
		  </conditions>
		  <action type="Rewrite" url="{R:1}/default.asp" />
		</rule>

        <rule name="Proxy ASP to ASP4" stopProcessing="true">
		  <match url="^.*\.asp$" ignoreCase="true" />
		  <conditions>
			<add input="{HTTPS}" pattern="on" />
		  </conditions>
		  <action type="Rewrite" url="https://{HTTP_HOST}:8080/{R:0}" logRewrittenUrl="true" />
		</rule>

		<rule name="Proxy ASP to ASP4 (http)" stopProcessing="true">
		  <match url="^.*\.asp$" ignoreCase="true" />
		  <action type="Rewrite" url="http://{HTTP_HOST}:8080/{R:0}" logRewrittenUrl="true" />
		</rule>

      </rules>
    </rewrite>

  </system.webServer>
</configuration>

```

---

## How It Works

### 1. Handlers — Order Matters

The `<clear />` at the top wipes all default IIS handlers. This gives full, explicit control over what handles what. Handlers are evaluated **top to bottom** — the first match wins.

| Order | Handler | Matches | Executed by |
|-------|---------|---------|-------------|
| 1 | `php8` | `*.php` | FastCGI → `php-cgi.exe` |
| 2 | `PageHandlerFactory` (v2.0) | `*.aspx` | ASP.NET 2.0 integrated pipeline |
| 3 | `PageHandlerFactory` (v4.0) | `*.aspx` | ASP.NET 4.0 integrated pipeline |
| 4 | `StaticFile` | `*` (everything else) | IIS static file module |

The `StaticFile` handler is intentionally last — it acts as a catch-all fallback. Any file not matched by a more specific handler (PHP, ASPX) is served as a static file. This means `.html`, `.css`, `.js`, `.png`, `.jpg`, `.gif`, `.webp`, `.svg`, `.woff`, etc. are all served directly and efficiently by IIS without touching any scripting engine.

> **Note:** ASP4 (`.asp`) files are NOT handled here — they are caught by the rewrite rules below and proxied to ASP4 before a handler is ever needed.

---

### 2. Rewrite Rules — Directory Defaults and the ASP4 Proxy

Rewrite rules run **before** handlers. They can change the URL that IIS will ultimately process.

#### Rule 1 & 2: Root directory defaults

```
Request: http://example.com/
```

If `index.asp` exists in the root, the request is rewritten to `index.asp`. If not, it falls through and tries `default.asp`. This mimics the ASP4 default document behavior since `StaticFile` alone won't execute `.asp` files.

#### Rule 3 & 4: Subdirectory defaults

```
Request: http://example.com/shop/
```

Same logic, but for subdirectories. If `shop/index.asp` exists on disk, the request is rewritten to point to it. This allows clean directory-based URL structures for ASP4 applications.

#### Rule 5 & 6: Proxy `.asp` to ASP4

```
Request: http://example.com/page.asp?id=42
Rewritten to: http://example.com:8080/page.asp?id=42
```

Any URL ending in `.asp` is proxied to port 8080, where ASP4 runs as a separate process. Two rules handle this to correctly preserve the scheme:

- Rule 5 fires when `{HTTPS}` is `on` → rewrites to `https://`
- Rule 6 fires for all other requests → rewrites to `http://`

The `{HTTP_HOST}` server variable captures the current domain dynamically, so this works on `localhost`, a LAN IP, or any public domain without any changes to the config.

`stopProcessing="true"` ensures no further rules are evaluated once a `.asp` match is found.

---

### 3. The ASP4 Proxy (Application Request Routing)

The proxy functionality depends on **IIS Application Request Routing (ARR)**. ARR must be installed and its proxy feature enabled:

1. Open IIS Manager
2. Click the server node (top level)
3. Open **Application Request Routing Cache**
4. Click **Server Proxy Settings**
5. Check **Enable proxy** and click Apply

With ARR enabled, the rewrite rules act as a full reverse proxy — forwarding the complete HTTP request to port 8080, including:

- Query string parameters
- POST body (form fields)
- File uploads (multipart/form-data)
- Binary data
- All request headers

The response from ASP4 is returned transparently to the browser, as if IIS handled it directly.

---

## Request Flow Diagram

```
Incoming Request
      │
      ▼
 Rewrite Rules
      │
      ├─ URL ends in .asp? ──────────────────► Proxy to :8080 (ASP4)
      │
      ├─ URL is "/" or "/dir/"? ─────────────► Rewrite to index.asp or default.asp
      │                                         (then caught by proxy rule above)
      │
      ▼
 Handler Matching
      │
      ├─ *.php ──────────────────────────────► FastCGI → php-cgi.exe
      │
      ├─ *.aspx ─────────────────────────────► ASP.NET PageHandlerFactory
      │
      └─ Everything else ────────────────────► IIS StaticFile module
```

---

## Flexibility of This Setup

This configuration is deliberately modular. Each technology stack is independent and can be added, removed or swapped without affecting the others.

**Adding a new language or handler** is as simple as inserting a new `<add>` entry in the handlers section above the `StaticFile` catch-all. For example, adding Node.js via HttpPlatformHandler, Python via FastCGI, or a Go binary via reverse proxy would each follow the same pattern.

**The ASP4 backend on port 8080 can be any HTTP server** — the reference ASP4 engine, a Node.js server, an Apache instance, or any other HTTP server. As long as it listens on port 8080, the proxy is transparent.

**The domain is never hardcoded.** Using `{HTTP_HOST}` means the same `web.config` works in development (`localhost`), on a staging server, and in production under any domain name without modification.

**HTTPS is handled automatically.** The two-rule approach for HTTP/HTTPS ensures the correct scheme is used when proxying, avoiding mixed-content issues on SSL sites.

**Static files never touch a scripting engine.** Because the `StaticFile` handler is a catch-all at the end and the proxy rules only match `.asp`, all static assets are served at full IIS speed with no overhead.

---

## Prerequisites

| Component | Purpose |
|-----------|---------|
| IIS with URL Rewrite Module | Rewrite and proxy rules |
| IIS Application Request Routing (ARR) | Full reverse proxy (POST, uploads, binary) |
| PHP via FastCGI | PHP execution (`php-cgi.exe` path must be updated) |
| ASP.NET 2.0 and/or 4.0 | ASPX execution |
| ASP4 running on port 8080 | ASP4 (`.asp`) execution |

---

## Configuration Checklist

- [ ] URL Rewrite Module installed in IIS
- [ ] ARR installed and proxy enabled in IIS Manager
- [ ] `pathtophp\php-cgi.exe` updated to the actual path of your PHP installation
- [ ] ASP4 running and listening on port 8080
- [ ] ASP.NET features enabled in Windows Features if ASPX is needed
