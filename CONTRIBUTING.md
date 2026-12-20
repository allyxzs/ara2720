# Contributing to ARA 2720 — Tracker · Amphibians

Thank you for helping improve this local-first, trilingual (EN/PT/ES) amphibian tracking agent.

## Principles
- **Local-first:** the page must work by opening `index.html` offline. Do not add trackers, remote fonts, analytics or required network calls. User records belong on the user's device unless they explicitly export them.
- **i18n parity:** every user-visible string added in English must also be added in Portuguese (`README.pt-BR.md` / PT labels) and Spanish (`README.es.md` / ES labels), with the same meaning and comparable detail. Never leave one language as a stub.
- **Wildlife ethics:** content must not encourage handling, collecting or relocating amphibians, and must not publish exact locations of sensitive species. Mention chytrid hygiene where fieldwork is described.

## Making a change
1. Edit `index.html`, the READMEs, `docs/guide.md` or `examples/scenarios.md` as needed, keeping the Tracker role and amphibian theme specific (calls, choruses, tadpoles, microhabitats, phenology).
2. Run the tests before committing:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass. The test script verifies required files, language parity markers and workflow contents.
3. Keep commits small and descriptive, one logical change per commit (for example, `Add Portuguese and Spanish READMEs`).
4. Open a pull request describing what changed, which languages were updated, and the test output.

## Reporting issues
Include browser, language selected, steps to reproduce, and whether the page was opened locally or via GitHub Pages. For identification content, cite a field guide or primary source and note uncertainty (cf./sp.) rather than asserting a species.

## Português
Contribua mantendo o princípio local-first (sem rastreadores nem chamadas de rede obrigatórias), a paridade trilíngue EN/PT/ES e a ética com anfíbios. Antes de enviar, execute `node tests/run.mjs` e confirme que todos os testes passam.

## Español
Contribuye manteniendo el principio local-first (sin rastreadores ni llamadas de red obligatorias), la paridad trilingüe EN/PT/ES y la ética con los anfibios. Antes de enviar, ejecuta `node tests/run.mjs` y confirma que todas las pruebas pasan.
