# Looksmaxx AM — GitHub Pages PWA

iOS 18-style dark looksmaxxing app. Take a morning selfie, get AI face analysis.

## Deploy to GitHub Pages (5 minutes)

### Step 1 — Create a GitHub account
Go to https://github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the **+** icon → **New repository**
2. Name it: `looksmaxx-am`
3. Set to **Public**
4. Click **Create repository**

### Step 3 — Upload the files
1. On your new repo page, click **uploading an existing file**
2. Drag and drop ALL files from this folder:
   - `index.html`
   - `manifest.json`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
3. Scroll down, click **Commit changes**

### Step 4 — Enable GitHub Pages
1. Go to **Settings** tab of your repo
2. Scroll to **Pages** section (left sidebar)
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main** / folder: **/ (root)**
5. Click **Save**

### Step 5 — Install on Android
1. Wait ~60 seconds, then visit:
   `https://YOUR-USERNAME.github.io/looksmaxx-am`
2. Open in **Chrome** on your Android phone
3. Tap the **three-dot menu** (top right)
4. Tap **Add to home screen**
5. Tap **Install** → done!

The app icon appears on your home screen and opens fullscreen like a native app.

## API Key
The app uses Anthropic's API via Claude.ai's built-in proxy (no key needed when running inside Claude).
When hosted on GitHub Pages, open index.html and add your Anthropic API key:

Find this line in the fetch call:
```
headers: { 'Content-Type': 'application/json' },
```
Add your key:
```
headers: { 'Content-Type': 'application/json', 'x-api-key': 'sk-ant-YOUR-KEY', 'anthropic-version': '2023-06-01' },
```
Get a free key at: https://console.anthropic.com

## Features
- Front camera selfie capture
- AI face analysis (jaw symmetry, eye alignment, bloat, mouth posture)
- Dark iOS 18-style UI
- Daily streak tracking
- 5-step routine checklist
- Installable PWA — works offline after first load
- Scan history stored locally on device
