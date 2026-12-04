# HalalForex — Official Website and Legal Documentation

This repository is the official public website and legal-documentation home for HalalForex.

Repository: https://github.com/adviceofgold/halalforex/

## GitHub Pages configuration

This repository already uses a `docs/` publishing directory. Keep the repository name and folder structure.

1. Upload/replace the contents of this package in the existing `adviceofgold/halalforex` repository.
2. Keep the `docs/` folder at the repository root.
3. In **Settings → Pages**, select **Deploy from a branch**.
4. Select branch `main` and folder `/docs`.
5. Save and wait for deployment.

Expected project site URL:
`https://adviceofgold.github.io/halalforex/`

Check the exact published URL shown in **Settings → Pages** before sharing it.

## Website pages

- `docs/index.html` — HalalForex homepage
- `docs/about/index.html` — About HalalForex / Halal ICT Engine
- `docs/bot/index.html` — Telegram bot profile, description and command reference
- `docs/channels/index.html` — Public and VIP channel overview
- `docs/channels/public.html` — Public channel details and publishing rules
- `docs/channels/vip.html` — Private VIP channel details and access lifecycle
- `docs/subscriptions/index.html` — Signals, VIP and Complete product structure
- `docs/privacy.html` — Privacy Policy (use this URL in BotFather)
- `docs/terms.html` — Terms of Service
- `docs/disclaimer.html` — Trading Risk Disclaimer
- `docs/contact.html` — Contact information
- `docs/sitemap.xml` — Sitemap

## Important URL change

The existing repository used `docs/index.html` as its Privacy Policy. In this adapted website, `docs/index.html` becomes the homepage and the Privacy Policy moves to:

`https://adviceofgold.github.io/halalforex/privacy.html`

After publishing, verify that exact URL and update the Privacy Policy URL in @BotFather. Do not continue using the old homepage URL as the privacy-policy URL.

## Proposed Telegram identity — verify before publication

- Bot display name: `HalalForex`
- Bot username: `@HalalForexBot` (proposed; confirm it is registered)
- Public channel display name: `HalalForex | Public`
- Public channel username: `@HalalForexPublic` (proposed; confirm it is registered)
- VIP channel display name: `HalalForex | VIP`
- VIP channel: private; do not publish its invite link or a public username.

## Product architecture represented

- Public channel: education, market commentary, announcements and selected successful paper-trading examples only. Label simulated results clearly; never represent them as live returns.
- VIP channel: private premium shared analysis/signals and verified reporting for entitled members.
- VIP execution: individual per-user execution, separate from payment processing; initial environment is demo.
- Intended payment methods: Whop and Telegram Stars.
- Intended products: Signals, VIP and Complete.
- Intended trial: three days, only where the live backend confirms eligibility.

Do not advertise any payment provider, trial, command, execution capability or feature unless it is actually implemented, tested and available.

## Complete before public launch

Replace all `[[...]]` placeholders throughout the site:
- Legal operator/business name and country/address as legally required
- Publication/effective date
- Monitored support and privacy email addresses
- Support Telegram contact, if used
- Minimum age and applicable eligibility rules
- Actual data-retention periods for account, payment, broker, support and log records
- Governing law and dispute venue
- Real prices, billing periods, trial conditions, cancellation and refund terms

Confirm the actual production data flows, hosting regions and third-party providers. Obtain qualified legal review. If operating from Morocco, assess applicable Moroccan data-protection requirements and CNDP obligations.

## Security — never commit

Keep trading-engine source private unless you intentionally want it public. Never upload:
- Telegram bot tokens or private VIP invite links
- Whop API keys, webhook secrets or customer/payment exports
- cTrader OAuth client secrets, access/refresh tokens or broker credentials
- `.env` files, private keys, certificates, database files, logs or user records

If a secret is committed, revoke/rotate it immediately. Deleting it in a later commit does not make it safe.

## Future custom domain

No domain is needed now. GitHub Pages works with the project URL above. Later, add a custom domain in **Settings → Pages**, configure the DNS records GitHub displays, enable HTTPS after verification, and update BotFather/payment-provider policy URLs. The site uses relative internal links to make a future domain migration easier.

## Legal notice

The legal pages are project-specific drafting templates, not legal advice or a guarantee of compliance. Publish only after completing placeholders and obtaining appropriate review.
