# ASPPY

### Classic ASP isn't dying. Windows just stopped being the only place it can live.

Microsoft is removing VBScript from Windows for good. When that happens, every Classic ASP application still running on `vbscript.dll` stops working — not because the code is bad, but because the ground it stands on is being pulled away.

**ASPPY is that ground, rebuilt.** It's a self-contained, pure-Python runtime that executes Classic ASP/VBScript pages — no `vbscript.dll`, no IIS dependency, no Windows requirement at all. Drop your existing `.asp` files onto it and they run. Unchanged. On Windows, Linux, macOS — even Android.

If you have a Classic ASP application you thought you'd be rewriting under duress in a year or two, you don't have to. That's the whole pitch.

---

## Why this matters

Every Classic ASP developer alive today knows the feeling: a codebase that's been quietly running for fifteen, twenty years, doing exactly what it's supposed to do, standing on a foundation that a vendor can deprecate on a roadmap slide. VBScript's last stable release was in 2010. Its retirement has been announced. When Phase 3 lands, `.asp` pages that depend on the native engine simply stop executing — no warning, no fallback, no negotiation.

The usual answer is "rewrite it." For a hobby project, fine. For the application that's been quietly running your business, your client's shop, your municipality's forms — a full rewrite is money, risk, and months you don't have, spent recreating behavior that already works.

**ASPPY exists so that answer doesn't have to be rewrite.** It's a bet that the right response to a scripting engine's death isn't a migration project — it's giving the language a new engine to run on, one that nobody can deprecate out from under you again, because it's yours.

---

## What you get

- **Your `.asp` code runs unmodified.** Request, Response, Session, Application, Server — the object model you already know, reimplemented in Python.
- **Freedom from Windows.** Host on a cheap Linux VPS instead of a Windows Server license. Develop on a Mac without a VM. Sit behind nginx or Apache instead of IIS. Python even runs on Android, if you want to see how far "anywhere" really goes.
- **A runtime that outlives the deprecation.** ASPPY bundles its own interpreter. Microsoft can remove VBScript from every future Windows release and it changes nothing for you.
- **Capabilities Classic ASP never had.** Native file uploads (`Request.Files`), one-line file downloads (`Response.File`), and built-in modules for ZIP, PDF generation, image manipulation, JSON, and mailbox access (POP3/IMAP) — no ActiveX, no COM registration, no third-party components.
- **A straightforward path in.** Point a reverse proxy at ASPPY for `.asp` requests, let it keep handling everything else. From the browser, nothing changes.

---

## This needs more than one maintainer

ASPPY runs real sites today, including production infrastructure I host myself. But Classic ASP has decades of edge cases, COM quirks, and "nobody remembers why this works" behavior baked into codebases across the world — and one person testing against one set of applications will never surface all of it.

If you're one of the people still running Classic ASP in production, you are the test suite this project actually needs. Point ASPPY at your application, see what breaks, and tell me. Every incompatibility reported is a piece of the VBScript object model someone else's legacy app was quietly depending on.

**Ways to get involved:**

- **Run it against your own `.asp` code** and open an issue for anything that doesn't behave the way IIS did.
- **Contribute a fix or a missing built-in** if you've already worked around the gap yourself — chances are someone else needs the same one.
- **Star and share the repo** if you know a team still sitting on Classic ASP wondering what happens after VBScript goes away. This is exactly the answer they're looking for.
- **Read the specs and the setup guides** below and try a real migration — even a small one. That's the feedback that shapes what ASPPY covers next.

Classic ASP has survived this long because it works. ASPPY is the bet that it can keep working — on better infrastructure, at a fraction of the hosting cost, without a rewrite — for as long as anyone still needs it to.

---

## Get started

```
python -m ASPPY/server.py [host] [port] [docroot]
```

```
python ASPPY/server.py 0.0.0.0 8080 www
```

Then browse to `http://localhost:8080/` — your `.asp` pages are already running.

**Where to go next:**

- [Why ASPPY Exists](https://github.com/PieterCooreman/ASPPY/wiki/Why-ASPPY-Exists:-Running-Classic-ASP-After-Microsoft-Kills-VBScript) — the full story on VBScript's deprecation and how ASPPY answers it
- [ASPPY Specifications](https://github.com/PieterCooreman/ASPPY/wiki/ASPPY-Specifications) — what's implemented, what's compatible, what's new
- [Replacing Classic ASP in IIS — Easy Way](https://github.com/PieterCooreman/ASPPY/wiki/Replacing-Classic-ASP-VBScript-by-ASPPY-in-IIS-%E2%80%90-Easy-way) and [Best of Both Worlds](https://github.com/PieterCooreman/ASPPY/wiki/Replacing-Classic-ASP-VBScript-by-ASPPY-in-IIS-%E2%80%90-Best-of-Both-Worlds) — drop ASPPY into an existing IIS setup
- [ASPPY React: Single-File SPA](https://github.com/PieterCooreman/ASPPY/wiki/ASPPY---React:-Single%E2%80%90File-SPA) — building modern frontends on top of it

---

© Pieter Cooreman · [ASPPY](https://github.com/PieterCooreman/ASPPY) is an open-source Classic ASP/VBScript runtime for Python · [Issues](https://github.com/PieterCooreman/ASPPY/issues)
