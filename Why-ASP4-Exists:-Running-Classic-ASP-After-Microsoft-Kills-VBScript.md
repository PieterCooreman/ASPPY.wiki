## The Problem

Classic ASP applications written in VBScript are facing an existential threat — not because ASP itself is broken, but because **Microsoft is removing VBScript from Windows entirely**.

Classic ASP relies on VBScript as its scripting engine. No VBScript means no Classic ASP. For organisations and developers running ASP applications that still work perfectly fine and serve real users, this is a serious problem.

ASP4 is the answer.

---

## Microsoft's VBScript Deprecation Timeline

VBScript (Visual Basic Scripting Edition) is a lightweight scripting language first introduced by Microsoft in 1996. It has been available as a system component in Windows and widely used for automating tasks and controlling applications, as well as embedded within HTML pages — commonly in conjunction with Active Server Pages (ASP).

Microsoft announced a phased deprecation plan in May 2024. The three phases are as follows:

- **Phase 1:** VBScript is pre-installed as a Feature on Demand (FOD) by default in Windows 11 24H2 and later, ensuring existing dependencies still work while organisations migrate away.
- **Phase 2 (from 2027):** The VBScript FOD will no longer be activated by default. Users who need it must manually enable it via Settings > System > Optional Features.
- **Phase 3:** VBScript will be fully retired and removed from future Windows releases, including all associated `.dll` files.

When Phase 3 arrives, all VBScript dynamic link libraries will be removed from Windows, and projects that rely on VBScript will stop functioning entirely.

---

## Why Microsoft Is Removing VBScript

This move is part of a broader strategy to remove Windows and Office features that threat actors use as attack vectors to deliver malware. Attackers have used VBScript in campaigns distributing strains like Lokibot, Emotet, Qbot, and DarkGate.

Microsoft states that technology has advanced over the years, giving rise to more powerful and versatile scripting languages such as JavaScript and PowerShell — languages that offer broader capabilities and are better suited for modern web development and automation tasks.

In short: VBScript is old, unmaintained, and a security liability. Its last stable release (5.8) dates back to 2010 — over fifteen years ago.

---

## The Impact on Classic ASP

Classic ASP applications written in VBScript will stop working once Phase 3 is reached. This affects:

- Websites and web applications built on Classic ASP
- Any server still running Windows where VBScript is removed or disabled
- Hosting environments that upgrade their OS without re-enabling VBScript as an optional feature

For many businesses, rewriting these applications from scratch in a modern language is not a realistic short-term option. The applications work, they serve users, and a full rewrite is expensive and risky.

---

## What ASP4 Is

ASP4 is a self-contained Classic ASP execution engine that runs **independently of the Windows VBScript component**. It bundles its own VBScript interpreter, meaning it does not depend on Windows to provide `vbscript.dll`.

This means:

- Classic ASP applications continue to run unchanged, even after Microsoft removes VBScript from Windows
- No rewrite of existing ASP code is required
- ASP4 runs as a standalone HTTP server (on port 8080 by default), sitting behind IIS as a reverse proxy
- IIS handles everything else — static files, PHP, ASPX — and transparently forwards `.asp` requests to ASP4

---

## How ASP4 Fits Into the IIS Setup

The `web.config` described in the companion wiki page routes `.asp` requests to ASP4 via IIS Application Request Routing (ARR). From the browser's perspective, nothing changes — the same URLs, the same responses, the same behaviour. ASP4 is completely invisible.

```
Browser → IIS (port 80/443)
              │
              ├─ *.php   → PHP via FastCGI
              ├─ *.aspx  → ASP.NET
              ├─ static  → IIS StaticFile module
              └─ *.asp   → ASP4 (port 8080)
```

When Microsoft eventually removes VBScript from Windows in Phase 3, IIS-hosted Classic ASP applications protected by this setup will continue running without interruption.

---

## Summary

| | Classic ASP on IIS (native) | Classic ASP via ASP4 |
|---|---|---|
| Depends on Windows VBScript | ✅ Yes | ❌ No |
| Survives Phase 3 removal | ❌ No | ✅ Yes |
| Code changes required | — | None |
| Works with existing IIS setup | ✅ Yes | ✅ Yes (via ARR proxy) |
| Handles static files, PHP, ASPX | ✅ Yes | ✅ Yes (IIS still handles these) |

ASP4 is not a workaround — it is a forward-compatible replacement engine that lets Classic ASP applications outlive the platform they were built on.
