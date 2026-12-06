# Requirements baseline

## Target audience
Prospective clients, academic evaluators, and multilingual visitors speaking Kazakh (`kk`), Russian (`ru`), English (`en`), Tajik (`tg`), and Turkish (`tr`) accessing the site from desktop and mobile browsers.

## User goals
- Switch the interface language seamlessly between 5 supported languages without page reloads.
- Browse structured portfolio/service information comfortably on both desktop screens and narrow mobile viewports (375px).
- Validate and submit an inquiry via the contact form with immediate feedback.

## Scope
- Responsive single-page multilingual web application built with Vite, vanilla JavaScript, CSS, and JSON translation bundles (`kk`, `ru`, `en`, `tg`, `tr`).
- Client-side form validation with `mailto:` composition and `localStorage` language persistence.
- Public HTTPS deployment on InfinityFree (`https://25b032389-tsis.infinityfreeapp.com`).

## Constraints
- Free static hosting environment (InfinityFree) with no backend runtime or database.
- Strict deadline (`2026-12-06 23:59`) and mandatory traceability across `requirements.csv`, `tests.csv`, and visual evidence.

## Risks
- Missing translation JSON bundles in production `dist/` builds causing `404` errors during language switching.
- Free hosting subdomain provisioning or FTP permission issues (`530 Access Denied`).

## Exclusions
- User authentication (`has_auth: false`), server-side database storage, and automated backend email dispatch.

## Backlog and iterations
- **Iteration 1:** Core responsive layout, 5-language i18n loader (`kk`, `ru`, `en`, `tg`, `tr`), client-side contact form validation, bug fixes in `src/main.js` and `vite.config.js`, and HTTPS deployment (`v1.0`).
