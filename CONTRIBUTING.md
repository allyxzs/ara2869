# Contributing to ARA 2869 · Heritage Guide · Ruins

Thank you for helping this local-first, trilingual (EN/PT/ES) history and heritage agent guide people through ruins well.

## Principles
- **Local-first:** `index.html` must work offline in a browser. No accounts, trackers, external fonts or network calls.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
- **Accessible guiding:** routes consider mobility, shade, water, toilets and rest stops.
- **Evidence first:** label legend as legend and fact as fact; never encourage climbing or taking fragments.

## Before you commit
Run the test suite with Node 20 or newer:

```sh
node tests/run.mjs
```

All checks must pass. If you add a feature, extend `tests/run.mjs` and update `docs/guide.md`, `examples/scenarios.md` and `CHANGELOG.md` in the same change.

## Pull requests
Keep each pull request focused, describe what changed in all three languages when user-facing, and mention how you verified it (tests, manual browser check, sources consulted).
