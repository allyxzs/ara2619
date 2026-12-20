# Contributing to ARA 2619

Thank you for improving this local-first, trilingual (EN/PT/ES) Landscape Guide · Forests agent.

## Principles
- **Local-first:** the core page must keep working from `index.html` without an account, server, tracking, or network dependency; guide notes stay on the device.
- **Trilingual parity:** every user-facing string, README change, guide section, and scenario must be updated in English, Português (pt-BR), and Español in the same change.
- **Guiding honesty:** state accessibility, distance, surface, hazards, and closures accurately; credit Indigenous and local knowledge and separate evidence from legend.

## Before you submit
1. Open `index.html` locally and switch through EN, PT, and ES, checking landscape terms in each language.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Keep commits small and descriptive, and update `CHANGELOG.md` for user-visible changes.
4. Do not add analytics, remote fonts, or third-party scripts without discussing the local-first impact first.
