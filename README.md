# Sky Dragon Runner — PWA → Signed Android APK

This folder is a complete, PWABuilder-ready Progressive Web App wrapping your
game unchanged. All original game code, HUD, characters, missions, settings,
and save data (`localStorage`) work exactly as before — the only additions are
the PWA plumbing (`manifest.json`, `service-worker.js`, icons, and a few
`<meta>`/`<link>` tags + a service-worker registration snippet at the bottom
of the script).

## Files
```
sky-dragon-pwa/
├── index.html              (your game + PWA tags + SW registration)
├── manifest.json           (app name, icons, landscape orientation, colors)
├── service-worker.js       (offline caching, cache-first)
└── icons/
    ├── icon-192.png
    ├── icon-512.png
    ├── icon-maskable-192.png
    └── icon-maskable-512.png
```

## Step 1 — Host it somewhere public over HTTPS
PWABuilder (and Android's TWA/Digital Asset Links) needs to fetch your
manifest and service worker from a real HTTPS URL. Free, zero-config options:

- **GitHub Pages**: push this folder to a repo, enable Pages in Settings →
  Pages → deploy from branch. You'll get a URL like
  `https://yourname.github.io/sky-dragon-pwa/`.
- **Netlify Drop**: go to https://app.netlify.com/drop and drag this folder
  in — gives you an instant HTTPS URL, no account needed.
- **Vercel / Firebase Hosting**: also work fine.

Test the URL in a mobile Chrome browser first — you should see an "Install
app" prompt, and the game should still play identically.

## Step 2 — Generate the signed APK (no Android Studio)

You have two equally valid no-Studio routes. Both just need Node.js + a JDK
installed on your computer (not in this chat).

### Option A — PWABuilder website (easiest)
1. Go to **https://www.pwabuilder.com**
2. Paste your hosted HTTPS URL and click **Start**.
3. It will read `manifest.json` automatically — confirm the icons/name look
   right (they will, since everything's already filled in).
4. Click **Package for Stores → Android**.
5. Leave "Signing key" on **"Create new"** (or upload your own `.keystore` if
   you already have one for updates).
6. Download the generated package. It contains a **signed, installable
   `app-release-signed.apk`** plus the keystore it generated (save that
   keystore somewhere safe — you need the same one for future updates).

This is the exact same signing pipeline Android Studio would use — PWABuilder
just runs it server-side for you.

### Option B — Bubblewrap CLI (fully local, scriptable, still no Studio)
```bash
npm install -g @bubblewrap/cli

# Point it at your hosted manifest
bubblewrap init --manifest https://yourname.github.io/sky-dragon-pwa/manifest.json

# Answer the prompts (package name e.g. com.kalki.skydragon, app name, etc.)
# It downloads its own local JDK + Android SDK build-tools automatically.

bubblewrap build
```
`bubblewrap build` outputs:
- `app-release-signed.apk` — ready to install (`adb install app-release-signed.apk`)
- `android.keystore` — your signing key; back this up for future app updates

Both routes produce a **real signed APK** you can side-load or upload to the
Play Console — no `.aab`/Studio project files to manage by hand.

## Notes
- The manifest locks `orientation: landscape` since the game canvas is a
  900×400 landscape stage — this matches the existing gameplay exactly.
- `display: fullscreen` hides the Android status bar for full immersion, with
  `standalone` as a fallback.
- The service worker caches the app shell (HTML, manifest, icons) so the game
  keeps working offline after first load — no gameplay change, just added
  resilience.
- Nothing about scoring, characters, missions, achievements, audio, or
  input handling was touched — only additive PWA metadata and a small SW
  registration snippet were appended to the very end of the existing
  `<script>` block.
