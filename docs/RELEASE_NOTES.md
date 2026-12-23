## TexLink 1.1.0 — Zotero 11 support

TexLink now supports both Zotero 10 and Zotero 11.

**Changed**
- Raised the maximum compatible Zotero version from `10.999` to `11.*`, so TexLink installs and auto-updates on Zotero 11.

**Fixed**
- Load the service script with `loadSubScriptWithOptions(..., { allowUnsafeURL: true })`, required by Firefox 153 for `jar:`/`file:` script loads, with a fallback for Zotero 10.
- Set `--menuitem-icon` alongside `list-style-image` on Tools menu items so icons remain visible with Zotero 11's new menu icon element.
- Kept the preferences pane's `onload` initialization used by Zotero 10 and 11, with a bounded polling fallback.

No changes to formula recognition, note format, or offline behavior. Recognition still runs fully locally with no API key, no cloud service, and no GPU.

Zotero 10.0–11.* · Windows / macOS / Linux · restart Zotero after upgrading.
