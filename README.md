# Liftnote

A workout logger for your phone. Type sets the way you write them in notes, and a coach tells you what to lift next time.

## Put it on your phone (free, about 5 minutes)

Liftnote is a web app. Once it's hosted at a web address you add it to your home screen, and it opens full screen and works offline like any other app.

### GitHub Pages
1. On github.com, create a new **public** repository called `liftnote`.
2. Click **Add file → Upload files** and drag in every file from this folder (`index.html`, `manifest.webmanifest`, `sw.js`, the three `icon-*.png` files). Commit.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After a minute or two the app is live at `https://<your-username>.github.io/liftnote/`.

### Add to your home screen
- **iPhone:** open the address in **Safari** → Share button → **Add to Home Screen**.
- **Android:** open it in **Chrome** → menu ⋮ → **Install app** (or *Add to Home screen*).

## Your data
- Everything is saved on the phone itself. Nothing is uploaded anywhere.
- Settings → **Back up everything** saves a .json file. Use **Restore a backup** to move to a new phone.
- Settings → **Import a log** takes notes text as you write it, or CSV exports from Strong, Hevy or a spreadsheet.

## Updating the app
Replace `index.html` in the repository with the new version, and change `VERSION` in `sw.js` (e.g. `liftnote-v2`) so phones fetch the update.
