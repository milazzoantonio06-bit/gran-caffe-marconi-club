# Gran Caffè Marconi Club

Progressive Web App (PWA) for the Gran Caffè Marconi loyalty program.

## Current status

This repository contains the first visual PWA shell and a GitHub Actions deployment workflow. The customer and admin forms are intentionally disabled: authentication, database permissions, QR validation, point accrual and reward redemption must be implemented and tested before real customer data is entered.

## Loyalty rules

- 1 point for each whole euro spent.
- No rounding: €5.50 earns 5 points; €10.90 earns 10 points.
- The shop owner scans the customer's personal QR and enters the receipt amount manually.
- Rewards and discounts will be configurable by the shop.

## Planned secure implementation

- Supabase Auth for customer and administrator access.
- Customer records linked to authenticated user IDs.
- Admin-only server-side operation for scanning a QR and crediting points.
- Atomic point accrual using integer cents and floor(amount_cents / 100).
- Server-side reward redemption with balance checks.
- Never expose the Supabase service-role key in browser code.

## Publish

The GitHub Actions workflow in `.github/workflows/pages.yml` deploys the static site to GitHub Pages when code is pushed to `main`. Enable GitHub Pages with **GitHub Actions** as the build and deployment source in repository Settings → Pages.

## Important

Do not enter real customer information in this preview. Configure and test Supabase authentication, Row Level Security and server-side operations before launch.