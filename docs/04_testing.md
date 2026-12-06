# Testing, security and quality

## Automated checks
- Production bundle verification via `npm run build` (Vite) ensuring all HTML, CSS, JS, and all five `i18n/*.json` files compile cleanly into `dist/`.
- Console verification in Safari Web Inspector confirming zero `404` or runtime JS errors when switching across `kk`, `ru`, `en`, `tg`, and `tr`.

## Manual user testing
- **Multilingual UI (`TC-01`):** Verified instant text updates across all 5 languages on live HTTPS URL (`docs/evidence/live_site_desktop_kk.png`, `live_site_desktop_ru.png`, `live_site_desktop_en.png`, `live_site_desktop_tg.png`, `live_site_desktop_tr.png`).
- **Mobile Responsiveness (`TC-02`):** Tested in Safari Responsive Design Mode at `375px` width (`docs/evidence/live_site_mobile_375.png`), confirming zero horizontal scrolling.
- **Contact Form Validation (`TC-03`):** Tested empty fields, malformed email addresses, short messages (< 10 chars), and valid `mailto:` launch (`docs/evidence/live_site_desktop_tr_3.png`).
- **Language Persistence (`TC-05`):** Verified `localStorage` retains selected language (`tr`) after full page reload.

## Defects and corrections
1. **`ReferenceError: currentLang is not defined` in `src/main.js`:** Fixed by explicitly declaring `let currentLang = localStorage.getItem('preferredLang') || 'en'` at module scope.
2. **Missing `tg.json` and `tr.json` in production build:** Updated `vite.config.js` copy plugin to include all 5 language files in `dist/i18n/`.
3. **InfinityFree FTP `530 Access Denied` on initial subdomain:** Provisioned a clean subdomain (`https://25b032389-tsis.infinityfreeapp.com`) and deployed verified static assets to `/htdocs`.

## HTTPS, input validation, secrets, authentication, failure handling, backup
- **HTTPS:** Served over valid TLS on `https://25b032389-tsis.infinityfreeapp.com`.
- **Input validation:** Client-side validation trims inputs, checks email regex, enforces minimum message length, and avoids `innerHTML` injection by using `textContent`.
- **Secrets & Auth:** Zero secrets in client code; `has_auth` is `false`.
- **Failure handling & Backup:** Graceful `try/catch` fallback to English if a translation file fails to load; full source versioned in GitHub (`v1.0`).
