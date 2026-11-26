# WoWForever Addons Catalog (`Kileak/wowforever-addons`)

Remote v2 addon catalog for **WoWForever Update Client**.

- **Live Catalog URL**: `https://raw.githubusercontent.com/Kileak/wowforever-addons/main/catalog.json`
- **ZIP Hosting**: GitHub Releases (`https://github.com/Kileak/wowforever-addons/releases/download/<tag>/<file>.zip`)

## Initial Publish Checklist

1. Create a **public** GitHub repository named `wowforever-addons` under `Kileak`.
2. Push this `catalog-repo/` directory to `main`:
   ```powershell
   cd D:\workspace\kforge\catalog-repo
   git init -b main
   git add .
   git commit -m "Initialize WoWForever v2 addon catalog with BestFriends 1.2.0"
   git remote add origin https://github.com/Kileak/wowforever-addons.git
   git push -u origin main
   ```
3. On GitHub, open **Releases -> Draft a new release**:
   - **Tag**: `best-friends-v1.2.0`
   - **Title**: `BestFriends v1.2.0 (WoW Forever)`
   - **Attach binary**: `D:\workspace\kforge\catalog-repo\dist-zips\BestFriends-forever-1.2.0.zip`
   - Click **Publish release**.

## Publishing Future Updates or New Addons

1. Ensure the addon's `.toc` file contains both headers:
   ```ini
   ## Version: 1.3.0
   ## X-MyClient-ID: best-friends
   ```
2. Package a clean release `.zip` (excludes `.git/`, `*.zip`, etc.):
   ```powershell
   node D:\workspace\kforge\scripts\package-addon.mjs `
     --source "C:\Games\WoWClassic\World of Warcraft\_forever_\Interface\AddOns\BestFriends" `
     --flavor forever `
     --repo "Kileak/wowforever-addons" `
     --out "D:\workspace\kforge\catalog-repo\dist-zips"
   ```
3. Create a GitHub Release with the printed tag (e.g. `best-friends-v1.3.0`) and attach the generated `.zip`.
4. Update `catalog.json` with the new `latestVersion` and `downloadUrl`, commit, and push to `main`.
5. Click **Sync Now** in WoWForever Update Client — the update appears immediately.
