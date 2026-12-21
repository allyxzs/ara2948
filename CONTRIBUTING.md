# Contributing to ARA 2948 — Everyday Guide · Repairs

Thanks for helping improve this local-first, trilingual (EN/PT/ES) home and everyday agent that guides small repairs step by step.

## Principles
- **Local-first:** `index.html` must work offline from a plain file or static hosting. No accounts, trackers, remote fonts, analytics, or required network calls. Notes stay on the device unless the user exports them.
- **Beginner-safe guidance:** steps must be reversible, one at a time, with simple-cause checks first and an explicit stop line for gas, electrical, flooding, sewage, and structural risks.
- **No bravado:** never encourage opening sealed equipment, bypassing safety devices, or improvising electrical/gas work.

## i18n parity
Every user-visible string, checklist, and scenario must exist in English, Portuguese (pt-BR), and Spanish with equivalent meaning. Update `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`, and in-page language data together. Keep placeholders and safety warnings consistent across all three.

## Run the tests
```sh
node tests/run.mjs
```
All checks must pass before a pull request. The suite verifies required files, trilingual markers, local-first constraints, and no placeholder text. Add or extend a check in `tests/run.mjs` for new features.

## Making changes
1. Small, focused changes; one concern per commit with a clear message.
2. No dependencies or build steps; plain HTML/CSS/JS and Markdown only.
3. Test with the network disabled and in all three languages.
4. Update `CHANGELOG.md` for user-visible changes.
5. Describe what changed, why, and how you tested it.

## Português
Mantenha o projeto local-first, sem contas nem rastreadores; preserve a paridade EN/PT/ES; rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el proyecto local-first, sin cuentas ni rastreadores; conserva la paridad EN/PT/ES; ejecuta `node tests/run.mjs` antes de enviar.
