# BillKit

Offline, single-file invoice & quote generator for freelancers and solo creators. Zero accounts, zero monthly fees.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Product landing page with an embedded live demo |
| `billkit-app.html` | The standalone, unlocked application delivered to customers |
| `terms.html`, `privacy.html`, `refund.html` | Legal pages for Paddle merchant review |

## Quick start

1. Open `billkit-app.html` in any modern browser (Chrome, Edge, Firefox or Safari). No install, no account and no internet connection required.
2. Fill in **From — My Business** once — the profile auto-saves in this browser.
3. Choose a saved client under **Bill To — Client**, or enter a new one and save it to the address book.
4. Add line items with quantity and rate, then adjust discount, tax and notes as needed.
5. Switch between **INVOICE** and **QUOTE**, pick a currency and accent color. The A4 preview updates as you type.
6. Use **Save Draft / Record** to keep the document in the local history. Load, duplicate, mark paid, or delete it later.

## Local storage and backups

- Your profile, client book, documents and settings live only in this browser's `localStorage` under `billkit_data_v1`. Nothing is uploaded.
- Clearing browser data, switching browsers, or using private/incognito mode erases that data. There is no server-side recovery.
- Click **Export JSON Backup** regularly and store the file somewhere safe. Use **Import JSON Backup** on the same or another device to restore everything.
- The landing page demo uses a separate key (`billkit_demo_data_v1`) and has PDF export disabled.

## PDF Export Tip

**Removing default browser headers & footers:** In your browser's print dialog, uncheck **Headers and footers** before saving as PDF so dates, local file URLs, and page numbers do not appear on your invoice.

Click **Export / Print PDF**, choose **Save as PDF**, set paper size to A4, and leave margins at the default. The app hides all editor panels and prints only the document.

## Purchase and delivery

- Checkout is wired for Paddle Billing v2 in live mode with the one-time price `pri_01m9a44e08bmw98kn2tjc74k0c` and the live client token in `index.html`.
- On completion, Paddle redirects buyers straight to the live app at `https://lxlgit.github.io/BillKit/billkit-app.html`. Configure the same file as the product's downloadable asset in Paddle so the receipt email includes it too.
- To keep a copy for offline use, use the browser's **Save Page As** (网页另存为) on the app page and save it as `billkit-app.html`, then open the saved file locally. The file is a plain static asset: no license check, account, or activation.

## Before publishing

- Use your real support address in place of `support@billkit.app` in the legal pages and `index.html`.
- Update the Ledgerly footer link if your URL differs.
- Upload all files to the repository root so relative links and the demo iframe resolve correctly.
