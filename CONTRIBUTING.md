# Contributing to ARA 3086 · Storyteller · Prophecies

Thanks for helping the Storyteller grow. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent: a single `index.html`, docs, examples and Node tests. No build step, account or server.

## Ground rules
- **Local-first:** no trackers, analytics, accounts or required network calls. The page must work offline after first load and by opening `index.html` directly.
- **i18n parity:** every user-facing string exists in EN, PT-BR and ES with the same meaning and tone; update all three READMEs and `docs/guide.md` in the same pull request.
- **Prophecies are story devices:** reflective and fictional, never medical, financial or fate claims about real people.
- **Privacy:** drafts and ledgers belong to the author; no sharing or sync by default.

## Development
1. Clone and open `index.html` in a browser.
2. Run the tests before committing:

   ```bash
   node tests/run.mjs
   ```

   Node 20+; CI (`.github/workflows/ci.yml`) runs exactly this on push and pull request.
3. Check EN/PT/ES in the page, READMEs and guide.
4. Small, specific commits, imperative subject (for example `Add prophecy twist example`).

## What to contribute
- Story seeds, prophecy lines, twist readings and foreshadowing-ledger examples, in all three languages.
- Scenarios in `examples/scenarios.md` (EN in full, PT/ES summaries).
- Accessibility: keyboard flow, contrast, reduced motion, screen-reader labels.
- Tests in `tests/run.mjs` for i18n parity and local-first guarantees.

## Pull requests
Describe the change, why, and test output. Flag any string you could not translate instead of merging a parity gap. Never commit secrets, personal drafts or artefacts in `.gitignore`.

## Português (resumo)
Mantenha o desenho local-first, a paridade EN/PT/ES e profecias como recurso de história. Rode `node tests/run.mjs` (Node 20+) antes do pull request; commits pequenos e específicos.

## Español (resumen)
Mantén el diseño local-first, la paridad EN/PT/ES y las profecías como recurso de historia. Ejecuta `node tests/run.mjs` (Node 20+) antes del pull request; commits pequeños y específicos.
