# veo3-flow-chrome-ext

![Moonshot Chrome Extension](https://github.m00nshots.store/assets/uploads/veo-3-ultra-banner.jpg)

> **Browser extension source for Moonshot (v5.8.21): Google Flow integration, server switching, and local project UI.**

[Official Website](https://veo.m00nshots.store) · [Telegram (@instm00nbot)](https://t.me/instm00nbot) · [Chrome v5.8.21](https://github.com/malapertness/veo3-flow-chrome-ext)

---

## Overview

Complete unpacked Chrome source package for **Moonshot (`v5.8.21`)**. Load it directly in Chrome, Edge, or Brave using Developer Mode to manage Google Flow workspaces and saved projects.

## Highlights

- **Manifest V3 Architecture** — compatible with Google Chrome (`119+`), Edge, Brave, and other Chromium browsers.
- **E2E Encrypted Sessions** — session delivery uses Web Crypto (`ECDH P-256` + `AES-256-GCM`).
- **Multi-Server Switching** — switch smoothly across available servers directly from the extension popup.
- **My Saved Projects** — browse and reopen saved Google Flow projects (`projects.html` / `projects.js`).
- **Built-in Update Helper** — lightweight update view (`update.html` / `update.js`) for staying on the latest build.
- **Self-Contained Fonts & Icons** — bundles `Inter` and `JetBrains Mono` variable fonts locally (`fonts/`).

## Installation (Unpacked in Chrome)

1. Clone or download this repository as a ZIP and extract it to a permanent folder.
2. Open `chrome://extensions` in Google Chrome (or Brave / Edge).
3. Enable **Developer mode** in the top-right corner.
4. Click **Load unpacked** and select the extracted folder containing `manifest.json`.
5. Pin **Moonshot** from the toolbar extensions menu and open the popup.

## Repository Structure

| File / Folder | Purpose |
|---|---|
| `manifest.json` | Manifest V3 configuration, permissions, content scripts, and icons |
| `background.js` | Background service worker coordinating session & tab workflows |
| `popup.html` / `popup.js` / `popup.css` | Main extension popup interface |
| `projects.html` / `projects.js` | Saved projects browser and launcher |
| `update.html` / `update.js` / `update.css` | Update checker interface |
| `cookie-core.js` / `credits-core.js` | Core session and credit state utilities |
| `flow-shield.js` / `mk-credit-guard.js` | Content scripts running on Google Flow pages |
| `fonts/` | Bundled `Inter` and `JetBrains Mono` variable fonts |
| `icon*.png`, `logo.png` | Extension icons and brand emblem |

## Permissions Summary

Per `manifest.json`, the extension requests:
- `cookies`, `storage`, `alarms`, `tabs`, `scripting`, `browsingData`, `webNavigation`, `management`, `declarativeNetRequest`, and `declarativeNetRequestWithHostAccess`
- Host access limited to Google Flow / Labs / Google APIs and `https://veo.m00nshots.store/*`

## Links

- **Website:** [https://veo.m00nshots.store](https://veo.m00nshots.store)
- **M00nshots Telegram Store Bot:** [@instm00nbot](https://t.me/instm00nbot)

## License

Released under the [MIT License](LICENSE).