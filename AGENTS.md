# GTA Daily Hub — Agent Instructions

> **Global server context & credentials:** Read `/var/www/t3-code/.agents/GLOBAL.md` for the server-wide project catalog, staging HTTP Basic Auth credentials, production SSH access, and server-only paths.
> Never put passwords, API keys, tokens, private keys, or personal server credentials in this file or any committed file.
> Also read `CLAUDE.md` in this repository for application/frontend coding conventions.

## Project overview

- **Application:** GTA Daily Hub — Laravel 10 game-news CMS. Read `CLAUDE.md`, `README.md`, and `docs/project-health.md` before application work. Preserve `resources/views/vendor/` and `resources/views/components/content-blocks.blade.php`.
- **Default branch:** `main`
- **Staging URL:** `https://gtadailyhub.oleksii-tarbeiev.com` (Nginx `/etc/nginx/sites-available/gta-staging` + PHP 8.3 FPM; protected by HTTP Basic Auth — see `/var/www/t3-code/.agents/GLOBAL.md`).
- **Production URL:** `https://www.gtadailyhub.com/` (shared hosting `gta-sites-prod`, PHP 8.2 / Composer 2.10 / Node 22 — SSH & remote paths in `GLOBAL.md`).

## Testing & visual verification

- **Always verify UI and HTTP behavior on `https://gtadailyhub.oleksii-tarbeiev.com`** using Basic Auth credentials from `GLOBAL.md`. Never substitute `localhost` / `php artisan serve`.
- **Automated tests:**
  ```sh
  APP_ENV=testing DB_DATABASE=gtadailyhub_testing php8.3 artisan test
  ```
- **Frontend build:** `npm ci --no-audit --no-fund && npm run build` (staging uses Node 18/npm 9; PHP 8.3 SQLite extension is installed for in-memory SQLite tests).
- **Production caveat:** `public/storage` was previously missing on production — review attachment handling before changing that link.

## Staging runtime & security rules

- Use `php8.3` for Artisan and `php8.3 /usr/local/bin/composer` for Composer on staging; keep code compatible with **PHP 8.2** for production.
- `/dev/` MUST remain blocked by Nginx (the repo's developer controller permits auto-login). Only `public/index.php` may execute; hidden files and arbitrary `.php` files are denied.
- Never print `git remote -v` (staging remote contains an embedded credential) or `.env` values.
- Never run demo/user seeders over staging or production databases. `public/storage` links to this checkout's storage.

## Deployment & rollback

- Staging first: verify tests, Blade compilation, asset build, and live browser behavior on `https://gtadailyhub.oleksii-tarbeiev.com`. Commit and push all verified task changes so `origin/main` contains the exact commit.
- Before production promotion: inspect the production checkout and incoming diff, back up its database, `.env`, uploads/storage, and current commit, and review dependency/migration/asset/cache effects. Apply a fast-forward-only exact-commit release; never edit production code directly.
- Verify public homepage, representative content, admin login, assets, and API behavior after release.
- **Rollback:** Restore the recorded previous commit and matching dependency/build state, restore DB/storage backups only if modified, clear Laravel caches, and re-verify.
