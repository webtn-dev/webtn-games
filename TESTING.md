# Testing the games collection

The repository's automated checks run on Node.js 22 with Chromium through Playwright.

## Run locally

```powershell
npm ci
npx playwright install chromium
npm run check
npm test
```

The Playwright suite covers the games hub, game pages, and key browser interactions. Run the commands from the repository root. A failed test retains traces and the HTML report under `playwright-report/`.

## GitHub Actions

The `checks` workflow runs on pushes to `main`, pull requests, and manual workflow dispatch. To start it manually, open **Actions → checks → Run workflow** and select the `main` branch.

This repository is a fork of [mashukui/web-games](https://github.com/mashukui/web-games). The upstream MIT license and original attribution remain applicable.
