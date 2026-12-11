# ChromiumOS: web desktop by Uzair Zahid

A ChromiumOS-style desktop that runs in any modern browser. It includes 14 apps, 30 games, multiple user accounts and offline support.

## Deploy for your team (pick one)

### 1. Netlify Drop (easiest, about 1 minute)
1. Open https://app.netlify.com/drop
2. Drag this whole `ChromiumOS` folder onto the page.
3. Share the `https://….netlify.app` link with your team.

### 2. GitHub Pages (free and permanent)
1. Create a new GitHub repository, for example `chromiumos`.
2. Upload every file in this folder, keeping the folder structure (`index.html` stays at the top level).
3. Go to Settings → Pages → Source: "Deploy from a branch" → `main` / root → Save.
4. Your link will be `https://<username>.github.io/chromiumos/`.

### 3. Local network (office or lab)
```bash
cd ChromiumOS
python3 -m http.server 8080
```
Teammates on the same Wi-Fi open `http://<your-ip>:8080`.

> Opening `index.html` by double-clicking won't work fully. Browsers block games and storage on `file://` pages, so always serve the folder over http or https.

## Install it as an app
Over https or localhost, open the link in Chrome or Edge, then choose menu → **Install ChromiumOS**, or go to Settings → About ChromiumOS → Install. On iPhone, use Share → Add to Home Screen. After the first visit it also works offline.

## Accounts and data
- Every person has their own password, wallpaper, colours, files, notes, tasks, calendar and alarms.
- To add someone, use **Add person** on the lock screen, or Settings → Account → People on this device.
- Data is stored **in each browser** (localStorage and IndexedDB). Nothing is sent to a server, so each teammate's data stays on their own device.
- Passwords are salted SHA-256 hashes. They keep casual users out, but this is not bank-grade security.

## Features that need claude.ai
The **Claude** chat app only works when ChromiumOS is opened from its claude.ai artifact link. On a self-hosted copy it shows a short note instead. Everything else works anywhere.

## Updating
After changing any file, edit `VERSION` at the top of `sw.js` (for example `cos-3.2`). Installed copies then pick up the new version.

## Keyboard shortcuts
| Keys | Action |
|---|---|
| Ctrl + Alt + T | Terminal |
| Ctrl + Alt + L | Lock |
| F3 | Overview |
| Alt + [ / Alt + ] | Snap window left / right |
| Alt + = / Alt + − | Maximise / minimise |
| Ctrl + Shift + S / P | Capture bar / screenshot |
| Ctrl + Alt + / | All shortcuts |

Developed by **Uzair Zahid**.
