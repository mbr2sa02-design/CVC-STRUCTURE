# MBR2 CVC Structure System (installable app)

Plan the new structure (2 CVC per village): friendly spaces, CVC selection and profiles, RC allocation, and the RC map.
Works in Khmer and English. Works offline once installed (the map background needs internet).

## 1. Put it on GitHub Pages (one time, about 5 minutes)

1. Sign in at github.com, click **New repository**. Name it, for example, `mbr2-cvc-structure`. Choose **Public**.
   (The app contains no child data. Data is imported later and stays in each person's own browser.)
2. Click **uploading an existing file**. Drag in **everything inside this folder**, including the `icons` folder, `index.html`, `manifest.webmanifest`, `sw.js` and `.nojekyll`. Click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment** choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
4. After 1–2 minutes your link appears at the top of that page:
   `https://YOUR-USERNAME.github.io/mbr2-cvc-structure/`

## 2. Install on a phone or computer

- **Android (Chrome):** open the link → menu ⋮ → **Install app** (or **Add to Home screen**).
- **iPhone / iPad (Safari):** open the link → **Share** → **Add to Home Screen**.
- **Windows / Mac (Chrome or Edge):** open the link → click the **install icon** in the address bar (or menu → **Install**).

## 3. First use

1. Open the app → tab **2. Rules & Data** → **Choose Excel file** → pick the Volunteer Structure file.
2. Tab **3. Friendly Spaces** → create the spaces and set travel minutes (or use the map to place them).
3. Tab **7. RC Map** → **Sync from RC Mapping app** (log in like in the mapping app) to bring in RC pins.
4. Use **Backup (JSON)** often. Data is saved on that device only. To move to another device: Backup → Restore.

## 4. Publishing an update

Replace `index.html` in the repository (Add file → Upload files), and in `sw.js` change `const VERSION = 'v1'` to `'v2'`, `'v3'`, and so on. Users get the new version the next time they open the app online.

## Notes

- The map background (Esri / OpenStreetMap) needs internet. Pins, allocation and profiles work offline.
- Saving pins to the shared RC Mapping database needs internet and a login (the PIN is never stored).
- Each device keeps its own copy of the data. Use Backup / Restore to share a working copy between people.
