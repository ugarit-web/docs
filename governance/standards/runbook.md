# Ugarit Web Ecosystem — Operations & Release Runbook

## 1. Local Verification (`ugarit/ugarit`)

```powershell
Set-Location "j:\ugarit\ugarit-web\ugarit"
php scribe config:clear
php scribe migrate:fresh --seed --force
php scribe route:list
php ./vendor/bin/pest
```

## 2. End-to-End `ugarit new` Smoke Test

```powershell
# Always run in a clean ASCII path on Windows
Set-Location "J:\New folder (3)"
ugarit new SmokeTest --no-interaction
Set-Location "J:\New folder (3)\SmokeTest"
php scribe migrate:fresh --seed --force
npm install; npm run build
php ./vendor/bin/pest
```

## 3. Global Installer Update

```powershell
composer clear-cache
composer global update ugarit/installer --no-interaction
ugarit new --help
```

## 4. Governance Check

```powershell
Set-Location "j:\ugarit\ugarit-web"
node "j:\ugarit\ugarit-ai\ai-governance\bin\governance.mjs" status
node "j:\ugarit\ugarit-ai\ai-governance\bin\governance.mjs" list:adr
```
