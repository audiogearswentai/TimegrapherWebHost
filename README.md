# TimegrapherWebHost

Static site hosting the public pages for the **JC Timegrapher** iOS app, served via GitHub Pages.

**Live URL:** https://audiogearswentai.github.io/TimegrapherWebHost/

| Page | URL |
| --- | --- |
| Landing | `/TimegrapherWebHost/` |
| Privacy Policy | `/TimegrapherWebHost/privacy.html` |
| Support | `/TimegrapherWebHost/support.html` |

These URLs are used in App Store Connect:
- **Privacy Policy URL** → `privacy.html`
- **Support URL** → `support.html`

## Enabling GitHub Pages

Repo → **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / `/ (root)`.
Give it a minute, then the site is live at the URL above.

## Editing

Plain HTML with a shared `_shared.css` (supports light/dark). Keep the privacy text in sync
with the in-app Privacy Policy screen in the app's `MoreView.swift`.
