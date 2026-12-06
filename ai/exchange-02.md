---
id: 2
date: 2026-12-06
tool: Gemini
model: Gemini Guided Learning
stage: implementation
---
## Prompt summary
Implement 5-language JSON localization (`kk`, `ru`, `en`, `tg`, `tr`) and fix `ReferenceError: currentLang is not defined`.

## Exact prompt
How do I load 5 JSON translation files dynamically in Vite without getting ReferenceError: currentLang is not defined?

## Complete response
Guided through declaring `let currentLang = localStorage.getItem('preferredLang') || 'en'` at the top of `src/main.js` and updating `vite.config.js` to copy all 5 JSON files into `dist/i18n/`.

## Output used
Module-scoped `currentLang` declaration and `vite.config.js` static copy rules.

## Problems found
`tg.json` and `tr.json` were initially missing from `dist/i18n/` after `npm run build`.

## Changes made
Updated `vite.config.js` and rebuilt `dist/`, verifying all 5 JSON files exist in the output folder.

## Verification sources
`npm run build` output and Safari Web Inspector Console (`TC-01`).
