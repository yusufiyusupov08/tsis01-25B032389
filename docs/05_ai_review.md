# AI workflow and agentic review

## Context given to the agent
The AI assistants (Bolt.new for initial UI scaffolding and Gemini for debugging, i18n verification, deployment troubleshooting, and documentation structuring) were provided with the project requirements (`kk`, `ru`, `en`, `tg`, `tr` support), `375px` mobile responsiveness constraints, Vite build configuration, and live browser console outputs.

## Review findings

| ID | Suggestion | Decision | Reason | Evidence (commit, file, test) |
| --- | --- | --- | --- | --- |
| R-01 | Generate initial responsive layout and CSS grid in Bolt.new | Accepted | Accelerated UI scaffolding and semantic HTML5 structure | `docs/evidence/v0_bolt_output.png`, `index.html` |
| R-02 | Use implicit global variable for active language state in `src/main.js` | Rejected / Fixed | Caused `ReferenceError: currentLang is not defined` in strict ES module mode; fixed with explicit `let currentLang` | `src/main.js`, `TC-01` |
| R-03 | Copy only `kk`, `ru`, `en` JSON files during Vite production build | Rejected / Fixed | Caused `404` errors when switching to Tajik (`tg`) or Turkish (`tr`); updated `vite.config.js` to copy all 5 JSON bundles | `vite.config.js`, `TC-01` |
| R-04 | Use client-side validation + `mailto:` instead of backend PHP script | Accepted | Compatible with static InfinityFree hosting without exposing credentials | `docs/04_testing.md`, `TC-03` |
| R-05 | Provision clean subdomain after FTP `530 Access Denied` on initial host | Accepted | Resolved hosting permission lock and enabled clean HTTPS deployment | `docs/06_deployment.md`, `TC-04` |
