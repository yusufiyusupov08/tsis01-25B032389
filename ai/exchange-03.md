---
id: 3
date: 2026-12-06
tool: Gemini
model: Gemini Guided Learning
stage: debugging
---
## Prompt summary
Resolve InfinityFree FTP `530 Access Denied` error and deploy static files to `/htdocs`.

## Exact prompt
FTP login fails with 530 Access Denied on InfinityFree; how do I upload the built site properly?

## Complete response
Diagnosed account-level FTP lock on the initial subdomain, recommended provisioning a clean subdomain (`25b032389-tsis.infinityfreeapp.com`), and uploading `dist/` assets into `/htdocs` via `filemanager.ai`.

## Output used
Clean deployment workflow into `/htdocs` and removal of default `index2.html` placeholder.

## Problems found
macOS ZIP compression added a `__MACOSX` metadata folder inside `/htdocs`.

## Changes made
Removed `__MACOSX` and `index2.html` from `/htdocs` and verified HTTPS loading at `https://25b032389-tsis.infinityfreeapp.com`.

## Verification sources
Live site checks (`docs/evidence/live_site_desktop_en.png`, `TC-04`).
