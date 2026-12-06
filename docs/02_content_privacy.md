# Content, privacy and ethics

## Content inventory (kk, ru, en)
All UI labels, navigation items, section descriptions, and form validation prompts are stored in structured JSON dictionaries under `src/i18n/` (`kk.json`, `ru.json`, `en.json`, plus extended support for `tg.json` and `tr.json`).

## Public / private / omitted
- **Public:** Multilingual UI text, general service/project overview, public contact email address, and client-side layout assets.
- **Private / Omitted:** Personal phone numbers, home addresses, student credentials, API keys, and hosting FTP passwords are strictly excluded from the repository and frontend bundle.

## Permissions
All code, layout components, and translation strings were generated and authored specifically for this assignment with no restricted third-party media.

## Risk assessment: oversharing, copyright, false claims, bias, account security
- **Oversharing:** Minimized by exposing only a dedicated contact email via `mailto:`.
- **Copyright:** Uses custom SVG favicon and standard system/web fonts without unlicensed assets.
- **False claims & bias:** Neutral, factual presentation across all five languages without exaggerated guarantees.
- **Account security:** No login system or user credential storage; hosting credentials kept outside Git.

## Contact method
Client-side validated contact form that validates name, email syntax, and message length (>= 10 characters) before opening the user's default mail client via `mailto:`.
