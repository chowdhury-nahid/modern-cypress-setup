# CLAUDE.md — modern-cypress-setup

## What this is
End-to-end test automation framework built with Cypress. Demonstrates Page Object Model, reusable facades, and CI/CD integration via GitHub Actions. Portfolio repo showing structured test architecture.

## Tech stack
- Cypress (JavaScript)
- GitHub Actions CI (`cypress-ci.yml`)
- MIT License

## Project structure
- `cypress/e2e/` — test specs
- `cypress/support/` — custom commands, page objects
- `cypress/fixtures/` — test data
- `cypress.config.js` — Cypress configuration
- `package.json` — dependencies and npm scripts

## Commands
```bash
npm install              # install dependencies
npx cypress open         # open Cypress GUI
npx cypress run          # headless run
npm test                 # run tests (if configured)
```

## Notes
- Needs ARCHITECTURE.md upgrade (tracked in life-ops career dimension, parked)
- Consider adding Playwright comparison or migration guide for portfolio value
