# GymPlan (installable web app)

Files in this folder (keep them together, in the same folder on GitHub):

- index.html          the app
- manifest.json       app name, colours, icons (makes it installable)
- sw.js               service worker (lets it open offline and load fast)
- icons/              app icons

## Put it on GitHub Pages
1. Upload ALL files and the icons folder to your repository (root or a folder).
2. Settings > Pages > deploy from the main branch.
3. Open https://YOUR-USERNAME.github.io/YOUR-REPO/ (must be https).

## Install on Android (Chrome)
Open the link > tap the "Install app" button on the page, or Chrome menu (three dots) > Install app / Add to Home screen.

## Install on iPhone (Safari)
Open the link in Safari > Share button > Add to Home Screen > Add.

## Install on a computer
Chrome or Edge > install icon at the right end of the address bar.

## After updating files
Change CACHE = "gymplan-v2" in sw.js to gymplan-v2 so phones fetch the new version.
