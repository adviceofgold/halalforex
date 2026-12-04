# HalalForex Legal Website

Public legal-documentation site for the HalalForex Telegram bot and related services.

## Files

- `docs/index.html` — Privacy Policy (GitHub Pages home page)
- `docs/terms.html` — Terms of Service
- `docs/disclaimer.html` — Trading Disclaimer
- `docs/contact.html` — Contact details

## Before publishing

1. Replace every `[INSERT ...]` placeholder.
2. Confirm the actual data collected by the deployed bot and remove any feature not enabled.
3. Confirm the actual providers, hosting regions, retention periods, support contact and legal operator identity.
4. Review the documents for applicable jurisdictions with a qualified legal professional.
5. Never add bot tokens, OAuth secrets, API keys, database files, customer records or private invite links to this repository.

## Publish with GitHub Pages

1. Create a **public** repository named `halalforex-legal`.
2. Upload this repository's contents, preserving the `docs/` folder.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/docs`, then click **Save**.
6. Wait for deployment. GitHub Pages will show the published URL in Settings → Pages.
7. Test the homepage and each document in a private/incognito browser window.

The expected project-site URL is:

`https://YOUR-GITHUB-USERNAME.github.io/halalforex-legal/`

Replace `YOUR-GITHUB-USERNAME` with the exact GitHub username. Do not enter this placeholder URL in BotFather.

## Telegram

In `@BotFather`, use `/mybots`, select `@HalalForexBot`, open **Bot Settings / Edit Bot / Edit Privacy Policy** (menu labels can vary), and paste the verified HTTPS URL shown by GitHub Pages. If that menu is not available, use BotFather's current bot-editing interface and its privacy-policy setting.

## Updates

Edit the relevant file in `docs/` and commit the change. GitHub Pages republishes from the configured branch and folder.
