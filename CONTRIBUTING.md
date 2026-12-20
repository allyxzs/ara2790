# Contributing to ARA 2790 — Tracker · Turtles

Thank you for helping improve this local-first, trilingual (EN/PT/ES) turtle-tracking agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, server, tracking or external requests. Observation data stays on the user's device.
- **Animal welfare first:** tracking guidance must never encourage handling turtles, digging nests, or approaching nesting females or hatchlings.
- **i18n parity:** every user-facing string and document section must exist in English, Portuguese (pt-BR) and Spanish (es) with equivalent meaning. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.

## Development
1. Open `index.html` directly in a browser to try changes.
2. Run the test suite before committing:

   ```sh
   node tests/run.mjs
   ```

3. Keep changes small and specific, with a clear commit message describing the tracker behaviour or documentation changed.
4. If you add a field (for example tide, track width or nest markers), add it to the guide in `docs/guide.md` in all three languages and to an example in `examples/scenarios.md`.

## Reporting observations or bugs
Describe the turtle behaviour, habitat (beach, river, pond), date, weather and what the agent showed. Never publish exact nest locations publicly; share sensitive locations only with local conservation authorities.
