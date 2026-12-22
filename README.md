# AGROVERSE AI — GitHub & Android APK Guide

**One Platform. Every Farmer. Infinite Possibilities.**

Is ZIP folder me aapka pura **AGROVERSE AI** app, custom app icon, PWA files, aur automatic Android APK banane wala **GitHub Actions** workflow ready hai.

## Is Folder Me Kya-Kya Hai?
- `index.html` — Pura AGROVERSE AI app (PWA manifest + icon + offline service worker ke sath)
- `manifest.json` — App name, theme color, standalone mode, aur icons ki settings
- `sw.js` — Offline caching service worker
- `.nojekyll` — GitHub Pages ke liye (taaki hidden files/folders ignore na hon)
- `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `icon-1024.png` — Custom app icons
- `resources/icon.png` aur `resources/splash.png` — Android build icon & splash screen
- `package.json` & `capacitor.config.json` — Capacitor Android configuration
- `.github/workflows/build-apk.yml` — GitHub Actions automatic APK builder

---

## Option A: GitHub Actions Se Seedha APK Banayein (Bina Android Studio Ke)
1. **Unzip karein**: Pehle is ZIP file ko apne computer/phone me extract karein.
2. **GitHub Repo banayein**: GitHub.com par login karein → **New repository** → naam dein `agroverse-ai` → **Public** rakhein → **Create repository**.
3. **Files upload karein**: Repo me **Add file → Upload files** par click karein aur extract kiye hue saare files & folders (`.github` aur `.nojekyll` samet!) drag-and-drop karke **Commit changes** dabayein.
   - *Tip:* Agar phone ya web UI se hidden `.github` folder miss ho jaye, toh repo me manually **Add file → Create new file** par jaakar path likhein `.github/workflows/build-apk.yml` aur usme workflow file ka code paste kar dein.
4. **APK Build chalayein**: Repo ke **Actions** tab me jayein → agar build auto start na ho toh **"Build AGROVERSE AI Android APK"** workflow select karke **Run workflow** dabayein.
5. **APK download karein**: ~3–5 minute me green tick aayega → us run par click karein → neeche **Artifacts** section me **`AGROVERSE-AI-debug-apk`** download karke phone me install kar lein!

---

## Option B: GitHub Pages + PWABuilder Se APK Banayein
1. Files upload karne ke baad GitHub repo ki **Settings → Pages** me jayein.
2. **Source**: `Deploy from a branch` → Branch: `main` / `/ (root)` → **Save**.
3. 1–2 minute me aapko live link milega: `https://<aapka-username>.github.io/agroverse-ai/`
4. [PWABuilder.com](https://www.pwabuilder.com/) par woh link paste karein → **Package for stores → Android** → `.apk` download karein.

*Note:* First-time APK install karte waqt phone me **"Install unknown apps"** allow karna padega.
