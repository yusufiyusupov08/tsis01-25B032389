# Reflection (400-600 words)

## From first prompt to launch
Building and launching this multilingual web application demonstrated how rapid AI-assisted prototyping pairs with systematic engineering verification. Starting from an initial layout scaffold generated in Bolt.new, the project evolved into a responsive five-language static site supporting Kazakh (`kk`), Russian (`ru`), English (`en`), Tajik (`tg`), and Turkish (`tr`). Rather than treating generated code as production-ready, each layer—from ES module state management to Vite asset bundling and live HTTPS hosting on InfinityFree—required methodical inspection and iterative debugging.

## What I verified
During integration and testing, several subtle defects emerged that automated generation alone did not catch. First, strict ES module execution surfaced a `ReferenceError: currentLang is not defined` in `src/main.js`, which was resolved by explicitly initializing module-scoped state backed by `localStorage`. Second, inspecting the production bundle revealed that `tg.json` and `tr.json` were omitted from `dist/i18n/`, which would have caused `404` failures on the live server; updating `vite.config.js` ensured all five translation dictionaries were packaged consistently. Finally, when the initial hosting account returned an FTP `530 Access Denied` error, provisioning a clean subdomain (`https://25b032389-tsis.infinityfreeapp.com`) and uploading the verified `dist/` artifacts into `/htdocs` restored a clean deployment pipeline. Every acceptance criterion (`AC-01` through `AC-05`) was subsequently verified in Safari Desktop and Responsive Design Mode (`375px`) and documented with timestamped visual evidence.

## Remaining limitations
Because the site is hosted on a free static tier without server-side execution, the contact form relies on client-side validation and a `mailto:` handoff rather than direct SMTP delivery. Additionally, translations are maintained in static JSON files rather than a dynamic CMS.

## Next improvement
In a future iteration, I would integrate a serverless form endpoint (such as Formspree or Cloudflare Workers) with spam protection for seamless message delivery, add automated end-to-end Playwright tests in GitHub Actions to validate all five locales on every push, and configure automated CI/CD deployment.
