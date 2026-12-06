# Deployment and launch

## Hosting platforms (all must use HTTPS)
- **Production Static Hosting:** InfinityFree (`infinityfreeapp.com` with free SSL/TLS enabled).
- **Source Control:** GitHub (`https://github.com/yusufiyusupov08/tsis01-25B032389`).

## Public URL
https://25b032389-tsis.infinityfreeapp.com

## Release tag
`v1.0`

## Launch date
2026-12-06

## Screenshots
- Desktop multilingual verification: `docs/evidence/live_site_desktop_kk.png`, `docs/evidence/live_site_desktop_ru.png`, `docs/evidence/live_site_desktop_en.png`, `docs/evidence/live_site_desktop_tg.png`, `docs/evidence/live_site_desktop_tr.png`
- Mobile viewport (`375px`): `docs/evidence/live_site_mobile_375.png`
- Form validation: `docs/evidence/live_site_desktop_tr_3.png`
- Initial prototyping output: `docs/evidence/v0_bolt_output.png`

## Checks on hosted site
- Verified HTTPS padlock and valid certificate on `https://25b032389-tsis.infinityfreeapp.com`.
- Tested all 5 language buttons (`KK`, `RU`, `EN`, `TG`, `TR`) with zero `404` or runtime errors in Safari Web Inspector Console.
- Verified responsive layout at `375px` width with no horizontal overflow.
- Verified contact form validation and `mailto:` trigger.

## Hosting limitations
- Static-only execution environment on free tier (no Node.js/PHP backend mail relay).
- Manual deployment via Web File Manager (`filemanager.ai`) into `/htdocs` after initial FTP `530 Access Denied` restriction.
