<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/bwise-logo-on-dark.svg">
    <img src="logo/bwise-logo.svg" alt="bwise by be bodywise" width="280">
  </picture>
</p>

# bwise

bwise is a product-fit and progress app for Be Bodywise customers.

**Try it:** https://claude.ai/artifact/U78YxxYnY591Ey5aCE2Jkx

## The problem it solves

Be Bodywise sells a wide range of hair, skin and supplement products. Customers
told us the hard part is not finding products for a concern but knowing which
ones actually suit *them*: their hair or skin, their routine, their health, and
what they already take. When a product doesn't fit, they stop early and decide
it doesn't work.

bwise answers that question before purchase and supports the customer after it:

- **Find what suits me:** a short set of questions ends on a ranked list of
  products that fit her, with the reasons for each.
- **Check a product:** a verdict on whether one specific product suits her.
- **Today and progress:** a daily plan and a day-by-day journey so she knows
  what to expect and when.

Where nothing is a safe fit (for example, while under a doctor's treatment),
the app says so and shows the full range for that concern instead of a dead end.

## How it is built

- A single self-contained HTML file (`index.html`): no build step, no server,
  no account.
- All answers and progress are stored only in the visitor's own browser
  (`localStorage` / `sessionStorage`). Nothing is sent anywhere.
- Product information links to the public Be Bodywise website.
- `logo/` holds the app's logo and icon files.

To run it locally, download `index.html` and open it in any modern browser.

## Context

Built for the Mosaic Fellowship task "Speak to Customers, Build the Solution",
based on customer interviews and an analysis of Play Store reviews. The app
contains no customer names, phone numbers or other personal information.

bwise is an independent concept and is not an official Be Bodywise product.
