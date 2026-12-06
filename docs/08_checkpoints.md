# Supervision checkpoints

## 01 Requirements
- Defined target audience, 5-language scope (`kk`, `ru`, `en`, `tg`, `tr`), constraints, and `REQ-01`–`REQ-05` / `AC-01`–`AC-05` in `docs/01_requirements.md` and `docs/requirements.csv`.

## 02 Design
- Documented single-page architecture, `data-i18n` DOM binding, `localStorage` persistence, and privacy/ethics boundaries in `docs/02_content_privacy.md` and `docs/03_design.md`.

## 03 Prototype
- Generated initial responsive UI in Bolt.new (`docs/evidence/v0_bolt_output.png`) and modularized Vite + JSON i18n structure.

## 04 Quality
- Executed test cases `TC-01`–`TC-05`, resolved `currentLang` `ReferenceError` and Vite JSON bundling bugs, and logged evidence in `docs/tests.csv` and `docs/04_testing.md`.

## 05 Launch
- Deployed to `https://25b032389-tsis.infinityfreeapp.com` over HTTPS, finalized `submission.json`, and tagged release `v1.0`.
