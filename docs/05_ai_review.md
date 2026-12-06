# AI workflow and agentic review

## Context given to the agent
Provided project requirements, 5-language target scope (`kk`, `ru`, `en`, `tg`, `tr`), modular Vite static build architecture, InfinityFree HTTPS hosting constraints, and automated DOM marker rules (`data-testid`, `data-section`).

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Explicitly declare `let currentLang = DEFAULT_LANG` in `src/main.js` to fix strict ES module `ReferenceError`. | accepted | Prevents runtime crash during language switching in production builds. | `25e2ed5`, `src/main.js`, `T-05` |
| R-02 | Add a Vite `closeBundle` hook to copy all 5 JSON dictionaries into `dist/i18n/`. | accepted | Ensures `tg.json` and `tr.json` do not return `404` on static hosting. | `25e2ed5`, `vite.config.js`, `T-04` |
| R-03 | Use `textContent` instead of `innerHTML` when injecting localized strings into DOM nodes. | accepted | Eliminates DOM XSS vectors while rendering translation strings. | `25e2ed5`, `src/main.js`, `T-12` |
| R-04 | Use `Kazak-Britişk Teknik Üniversitesi` in `tr.json` for KBTU translation. | corrected | `Britişk` is a Russian phonetic calque; corrected to official Turkish `Kazakistan-Britanya Teknik Üniversitesi`. | `d367c43`, `src/i18n/tr.json`, `T-04` |
| R-05 | Add a PHP/Node backend mail relay script for the contact form. | rejected | InfinityFree static setup and project constraints (`has_auth: false`) favor zero-backend `mailto:` handoff without server attack surface. | `submission.json`, `src/main.js`, `T-08` |
