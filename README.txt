Ta Eis Heauton — GitHub Pages PWA + Automatic Gist Sync Setup

1. Host the PWA on GitHub Pages (2 minutes):
   - Create a new GitHub repository (e.g., ta-eis-heauton-planner).
   - Upload all files from this ZIP (index.html, manifest.json, sw.js, icon-192.png, icon-512.png).
   - Go to Repository Settings -> Pages -> Source: Deploy from a branch -> main / (root) -> Save.
   - Wait ~1 minute for your https://<username>.github.io/<repo>/ URL to go live.

2. Install as a Home-Screen App:
   - iPhone (Safari): Open your GitHub Pages URL -> Share -> Add to Home Screen.
   - Android (Chrome): Open URL -> Menu -> Install app / Add to Home screen.
   - Desktop (Chrome/Edge): Click the Install icon in the address bar.

3. Enable Automatic Phone <-> Computer Sync (Secret GitHub Gist):
   - On GitHub, go to Settings -> Developer settings -> Personal access tokens -> Tokens (classic).
   - Generate a new token and check ONLY the "gist" scope. Copy the token.
   - Open your planner -> Settings -> GitHub Gist Auto-Sync.
   - Paste your token, leave Gist ID blank, and tap "Connect & Sync Now".
   - Copy the generated Gist ID. On your second device, paste the same token and Gist ID, then tap "Connect & Sync Now".
