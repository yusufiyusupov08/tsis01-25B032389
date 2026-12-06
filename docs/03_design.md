# Design

## Sitemap and wireframes
Single-page structure consisting of a sticky top navigation bar (brand logo, section links, 5-language switcher `KK | RU | EN | TG | TR`, mobile menu toggle), Hero section, Core Sections/Cards, Interactive Contact Form, and Footer.

## UML diagrams
Architecture and user interaction flows are documented in `docs/diagrams/` (language switching sequence and client-side form validation flow).

## Architecture and page structure
- `index.html`: Semantic HTML5 landmarks (`<header>`, `<main>`, `<section>`, `<footer>`) annotated with `data-i18n` attributes.
- `src/main.js`: Modular state controller managing `currentLang`, dynamic `fetch()` loading of JSON dictionaries, DOM text replacement, and form validation.
- `src/i18n/*.json`: Decoupled translation key-value dictionaries for `kk`, `ru`, `en`, `tg`, and `tr`.

## Navigation
Top navigation bar with smooth anchor scrolling on desktop and a collapsible mobile menu at narrow viewports (`<= 768px`, tested down to `375px`).

## Language switching
Clicking any language button triggers `setLanguage(lang)`, fetches `./i18n/${lang}.json`, updates all `[data-i18n]` nodes and `<html lang="...">`, highlights the active button, and stores the choice in `localStorage`.

## Storage
Uses browser `localStorage` (`preferredLang`) solely to persist the user's selected interface language across reloads; no cookies or server databases are used.

## Design decisions and trade-offs
- **Static JSON i18n vs. heavy framework:** Chosen for fast load times and zero-backend compatibility on InfinityFree, requiring explicit build-time copying of JSON files in `vite.config.js`.
- **`mailto:` handoff vs. backend API:** Chosen to eliminate server dependencies and secret exposure while still enforcing strict input validation.

## Reused components
Initial responsive layout scaffold generated with Bolt.new and refined manually for 5-language i18n stability and mobile overflow prevention.
