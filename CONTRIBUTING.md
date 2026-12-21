# Contributing to ARA 3028 · Myth Chronicler · Mythology

Thank you for helping keep this chronicle accurate, welcoming and useful. ARA 3028 is a local-first, trilingual (EN/PT/ES) Myth Chronicler that runs from a single `index.html` file.

## Principles

- **Local-first:** no accounts, no servers, no tracking and no network calls. User data (favorites, notes, language, theme and quiz score) stays in the browser under the `ara3028:` local-storage prefix.
- **Trilingual parity:** every user-facing string exists in English, Português and Español. When you change one language, update the other two in the same commit, and keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync.
- **True to the role:** content should serve the Myth Chronicler — lineages, eras, timelines, hero records and honest comparison of conflicting mythic versions. Note disagreements between traditions instead of silently picking one.
- **No dependencies:** no build step, no external fonts, scripts or stylesheets. Plain HTML, CSS and JavaScript only.

## Before you commit

1. Open `index.html` locally and try your change in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and specific, with messages that say what changed and why.

Continuous integration runs the same `node tests/run.mjs` command on every push and pull request.

## Português — resumo

Contribuições devem manter o projeto local-first (sem contas, servidores ou rede), a paridade trilíngue EN/PT/ES em todos os textos e o foco no papel de Cronista de Mitos, registrando divergências entre tradições. Antes de commitar, teste o `index.html` nos três idiomas e rode `node tests/run.mjs`.

## Español — resumen

Las contribuciones deben mantener el proyecto local-first (sin cuentas, servidores ni red), la paridad trilingüe EN/PT/ES en todos los textos y el enfoque en el papel de Cronista de Mitos, registrando las divergencias entre tradiciones. Antes de confirmar, prueba `index.html` en los tres idiomas y ejecuta `node tests/run.mjs`.
