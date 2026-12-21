# SUBSCRIPTION — installable web app (PWA)

All your subscriptions. One smart place.

This folder is the complete standalone version of SUBSCRIPTION. It has the same screens, calculations and data format as the claude.ai version. It runs on any free static web host and can be added to an iPad or iPhone Home Screen, where it opens full screen like a normal app and works offline.

## What's in the folder

| File | What it does |
|---|---|
| `index.html` | The whole app (layout, styles and code in one file) |
| `manifest.json` | App name, icons, colours, and "standalone" mode (no browser bars) |
| `sw.js` | Service worker: keeps a copy of the app files so it opens offline |
| `icons/` | App icons (Home Screen, Android, favicon, maskable) |
| `fonts/` | The Overpass font, stored locally so it works offline (SIL Open Font License, see `fonts/OFL-LICENSE.txt`) |
| `.nojekyll` | Tells GitHub Pages to publish the files exactly as they are |

There's no build step and nothing to install. The files are published exactly as they are.

---

## 1. Publish it for free on GitHub Pages (recommended)

GitHub Pages is free, uses HTTPS (required for installable apps), and doesn't expire. A computer is easiest for the upload. After that you only need the iPad.

1. **Unzip** `SUBSCRIPTION-PWA.zip`. You'll get a folder with `index.html`, `manifest.json`, `sw.js`, `icons` and `fonts` inside.
2. Go to **github.com** and create a free account (or sign in).
3. Click **+** (top right) → **New repository**.
   - Repository name: `subscription`
   - Choose **Public**. Free GitHub Pages needs a public repository. Only the app's code is public. Your subscription data never goes here.
   - Click **Create repository**.
4. On the new, empty repository page, click the link **uploading an existing file**.
5. Open the unzipped folder, select **everything inside it** (not the folder itself), and drag it onto the upload area. Check that `icons` and `fonts` show up as folders in the list.
   - `.nojekyll` is a hidden file. On a Mac press **Cmd + Shift + .** in Finder to show it. If it's missing, the site still works.
6. Click **Commit changes**.
7. Go to **Settings** (tab at the top of the repository) → **Pages** (left menu).
   - Under **Build and deployment → Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)** → **Save**.
8. Wait 1–3 minutes and refresh the Pages settings page. It shows your address, for example
   `https://YOUR-USERNAME.github.io/subscription/`
9. Open that address to check the app loads.

### Updating the app later
1. In `sw.js`, change `const VERSION = 'v1.0.0'` to a new number, such as `'v1.0.1'`. This tells installed copies there's an update.
2. Upload the changed files to the repository the same way (they replace the old ones) and commit.
3. The next time you open the app, a bar appears: **"A new version is ready" → Update now**. Your data isn't affected.

### Alternative: Netlify Drop (fastest, needs a free account to keep it)
Go to `app.netlify.com/drop` and drag the unzipped folder onto the page. You get an HTTPS address right away. Sites that aren't claimed are temporary, so sign up for a free account and claim it if you want to keep it. Netlify's free plan uses monthly credits, and each deploy uses some of them.

---

## 2. Add it to your iPad Home Screen

1. On the iPad, open your app's address in **Safari**.
2. Tap the **Share** button (a square with an arrow pointing up). On iPad it's at the top right of Safari.
3. Scroll down and tap **Add to Home Screen**.
4. Keep the name **SUBSCRIPTION**. If you see **Open as Web App**, leave it **on**. Tap **Add**.
5. Open **SUBSCRIPTION** from the Home Screen. It opens full screen without Safari's address bar.
6. Set it up **inside the Home Screen app**: complete onboarding or import a backup (see below).

> **Important:** the Home Screen app keeps its own storage, separate from Safari tabs. Anything you enter in a normal Safari tab won't appear in the Home Screen app. Install first, then enter or import your data.

The app also shows these steps in a small card the first time you open it in Safari, and under **How it works**. There's no "Install" button on iPad or iPhone because Safari doesn't let websites trigger installation. On Chrome or Edge on a computer or Android, the app shows a real **Install** button.

---

## 3. Where your data lives, and how to back it up

- **Stored on the device only.** Subscriptions, usage logs and settings are saved in the browser storage (localStorage) of this app on this device. Nothing is uploaded, and there's no account or server.
- **Updates don't touch your data.** The service worker only stores the app's files. Updating the app never reads, replaces or deletes your data.
- **Home Screen apps on iPad and iPhone** have their own storage and aren't subject to Safari's rule that clears website data after 7 days without use. The app also asks the browser to mark its storage as persistent.
- **You can still lose data** if you delete the app from the Home Screen, clear website data in iOS Settings, or reset the device. Back up regularly:
  - **Settings (gear icon) → Export JSON backup.** On iPad this opens the Share sheet. Choose **Save to Files** (iCloud Drive is a good place).
  - Settings shows the date of your last backup.
- **Restore or move to another device:** Settings → **Import backup** and pick the `.json` file. Subscriptions with the same ID are replaced by the backup's version. Others are kept.

### Moving your data from the claude.ai version
Data saved in the claude.ai artifact is stored in your Claude account and **doesn't transfer automatically** to this website. To move it:
1. Open the claude.ai version → Settings → **Export JSON backup** and save the file (for example to iCloud Drive).
2. Open the installed Home Screen app → on the first screen tap **Import backup**, or later go to Settings → **Import backup**, and choose that file.

The data format is identical, so subscriptions, history, daily usage logs, monthly totals and settings all carry over.

---

## 4. What works in this version and what doesn't

**Works:** everything in the claude.ai version: subscriptions, pause/cancel/history, cost analytics, the monthly usage report with daily and weekly charts, rankings, the renewal calendar, reminder timing, the calendar (.ics) export, CSV/JSON export, and the Advisor's quick questions (worked out on the device).

**Not included:**
- **Free-form AI chat and the "Review my subscriptions" button.** On claude.ai these use Claude through the artifact. A public website needs its own small server to keep an AI key secret, so they're hidden here. The quick questions still work.
- **Apple Screen Time.** A website can't read Screen Time on any browser. Usage is entered by you and always labelled **Manual**. Screen Time will come from the separate native iOS companion app (SwiftUI with FamilyControls/DeviceActivity), which is a different project from this PWA. The data format already supports `src: "screentime"` entries for when that app exists.
- **Notifications while the app is closed.** Reminders show on the Dashboard when you open the app. For alerts on the device, use **Renewals → Add renewals to my calendar (.ics)**, then on iPad choose **Save to Files**, open the file and tap **Add All**.

## Requirements
- iPadOS / iOS 16.4 or newer (Safari) recommended. Desktop Chrome, Edge, Safari and Firefox work in the browser.
- The site must be served over **HTTPS** for installation and offline use. GitHub Pages and Netlify do this automatically. Opening `index.html` straight from your computer works for a quick look but won't install or work offline.

## Test locally (optional, for developers)
```
cd SUBSCRIPTION-PWA
python3 -m http.server 8080
# open http://localhost:8080
```
