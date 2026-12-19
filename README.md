# Payout Ledger

A mobile-first checklist for processing batch payouts. Built for a small business that pays out to many clients across GCash, Maya, GoTyme and several banks.

**Live demo:** https://rmrr404.github.io/payout-ledger/

![Payout Ledger on a phone](screenshot.png)

## Problem

Payout requests arrive as a spreadsheet export. Each one was paid by hand: someone retyped the account number and name into the GCash, Maya or bank app, one at a time, with no reliable way to see which requests were already paid and which were still pending.

## Solution

Payout Ledger turns that list into a phone-friendly checklist:

- **Grouped by payment method**, so you can finish all GCash payouts, then Maya, then bank transfers
- **One-tap copy** of account number, account name and amount, so nothing is retyped
- **Name-mismatch flag** when the receiving account name differs from the requester's name, so it gets a second look before sending
- **"To Pay" / "Paid" tabs** with running totals and a progress bar
- **Search** by name or account number

## Tech stack

Plain HTML, CSS and JavaScript. No framework, no backend. One static page that reads `demo-data.json`, so it runs on any static host (here: GitHub Pages).

## Data and privacy

- `demo-data.json` is **fictional**: every name contains "Demo" and every account number is a placeholder.
- No real client data is in this repo. Real exports are ignored by `.gitignore`.
- Progress (paid / not paid) lives only in the open page. Refreshing starts over.

## Run locally

The page loads `demo-data.json` with `fetch`, which browsers block for files opened straight from disk (`file://`). In that case the page falls back to a 3-row sample. To see the full demo, serve the folder:

```bash
# any static server works, for example:
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:8000` (or the address the server prints).

## Status

Prototype. Next steps: upload the real Excel export in the browser instead of using a bundled file, and get feedback from the client.
