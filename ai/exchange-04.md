---
id: 4
date: 2026-12-06
tool: Gemini
model: Gemini Guided Learning
stage: testing
---
## Prompt summary
Verify mobile responsiveness at `375px` width and check browser console in Safari Web Inspector.

## Exact prompt
How do I inspect the live site at 375px width and check for console errors on macOS?

## Complete response
Provided step-by-step instructions to enable the Develop menu in Safari (`Cmd + ,` -> Advanced), open Responsive Design Mode (`Cmd + Option + R`) at `375px`, and verify zero console errors (`Cmd + Option + C`).

## Output used
Safari Responsive Design Mode verification procedure at `375px`.

## Problems found
None; layout stacked cleanly into a single column without horizontal scrolling.

## Changes made
Captured `docs/evidence/live_site_mobile_375.png` as visual evidence for `AC-02`.

## Verification sources
`docs/evidence/live_site_mobile_375.png` (`TC-02`).
