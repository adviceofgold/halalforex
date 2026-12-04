# HalalForex — Official Website and Legal Pages

This repository contains the public-facing HalalForex website and legal-information pages.

## GitHub Pages deployment

This project is prepared for the existing repository:

- Repository: `adviceofgold/halalforex`
- Branch: `main`
- GitHub Pages source: `/docs`
- Expected URL: https://adviceofgold.github.io/halalforex/

In GitHub, open **Settings → Pages**, select **Deploy from a branch**, choose `main` and `/docs`, then save.

## Website structure

- `docs/index.html` — homepage
- `docs/about/` — About HalalForex
- `docs/technology/` — technology and feature catalogue
- `docs/bot/` — Telegram bot and service overview
- `docs/channels/` — public and VIP channel information
- `docs/subscriptions/` — plans and pricing
- `docs/islamic/` — Islamic account awareness
- `docs/privacy.html` — privacy policy draft
- `docs/terms.html` — terms draft
- `docs/disclaimer.html` — trading disclaimer
- `docs/contact.html` — contact page
- `docs/assets/` — CSS, JavaScript and temporary brand mark

## Before publishing

1. Upload/replace the `docs/` folder in the existing repository.
2. Upload the updated `README.md`.
3. Replace the temporary SVG brand mark in `docs/assets/` with your approved logo if desired. Keep the same filename or update references in the HTML.
4. Review every legal page. Privacy and Terms contain placeholders and are not final legal advice.
5. Confirm the operator's legal identity, Saudi establishment/jurisdiction details, governing law, billing interval, trial conditions, refunds, renewals and privacy disclosures.
6. Confirm that all advertised features are actually available. The supplied feature lists contained overlapping implemented and planned items, so the site deliberately describes a feature catalogue and flags availability for verification.
7. Confirm that Whop and Telegram Stars checkout flows are active before representing them as available payment methods.
8. Confirm the displayed Stars prices, currency, billing period, tax treatment and cancellation terms.
9. Do not publish VIP invitation links, API credentials, bot tokens, broker credentials, customer records or private execution details.

## Important product and compliance wording

- The site does not claim Sharia certification. Swap-free status alone does not establish Sharia compliance.
- Forex, crypto and stocks are not described as automatically halal. Users should assess the specific instrument and contract with qualified guidance.
- Demo/paper results are simulated and are not actual customer profits.
- Live execution is not promised to every user or account. Any live feature must be separately enabled, authorized and verified.
- No trading returns or performance are guaranteed.

## Updating the design

Edit `docs/assets/style.css` for styling and `docs/assets/site.js` for the mobile navigation behavior. Pages use shared, relative-to-site-root asset URLs for GitHub Pages project hosting.


## Latest revision — 4 December 2026

- Refreshed the complete site package while preserving the `main` → `/docs` GitHub Pages deployment.
- Privacy Policy contains the supplied 15-section text, including the Saudi PDPL review note, third-party providers, international transfers, retention, rights, cookies and contact details.
- Terms and Disclaimer remain clearly marked as drafts where facts or legal review are outstanding.
- Unknown facts have not been invented. Bracketed legal and operational items must be completed using verified information before launch.
