# PackMate

**Rate calculation, quotes, orders and client accounts for corrugated box makers, in one Android app.**

Box manufacturers usually price every enquiry by hand: work out the sheet size, pick a reel, add up paper GSM, labour and overheads, then type a quotation on WhatsApp and chase the payment in a notebook. PackMate does the whole loop on the phone.

> Closed beta on Google Play. This repository is a showcase only: the source code and app builds are private.

<p>
  <img src="screenshots/01_rate_calculator.png" width="200" alt="Rate calculator with final rate per box">
  <img src="screenshots/02_new_quote.png" width="200" alt="Building a new quotation">
  <img src="screenshots/03_quote_detail.png" width="200" alt="Saved quotation">
  <img src="screenshots/04_order_tracking.png" width="200" alt="Order progress tracking">
</p>
<p>
  <img src="screenshots/05_orders.png" width="200" alt="Orders list">
  <img src="screenshots/06_client_ledger.png" width="200" alt="Client account ledger">
  <img src="screenshots/08_ledger_dark.png" width="200" alt="Client ledger in dark mode">
  <img src="screenshots/07_product_dark.png" width="200" alt="Product details in dark mode">
</p>

<sub>Screenshots use sample data.</sub>

## What it does

**Rate calculator**
- Die-cut layout for regular slotted, half and full boxes against the user's die machine size
- Reel selection, boxes across the reel, cut size and board weight
- Per-layer paper GSM for 3, 5 and 7 ply, with flute take-up
- Paper, labour, power, gum and maintenance costs, profit margin and GST, giving the final rate per box

**Quotes**
- Build a quotation from saved products or custom items, with GST shown separately
- Branded PDF with the business logo, terms and signature block
- Share straight to WhatsApp, or send a text summary to the client's chat
- Quote history with sent, accepted and lost tracking, and win rate

**Orders**
- Convert an accepted quote into an order in one tap
- Confirmed, in production, ready, dispatched and delivered, with dates
- Stock is taken out on dispatch and put back if the order is cancelled
- Optional invoice into the client's ledger on dispatch, and a WhatsApp status update to the client

**Clients and stock**
- Party ledger: invoices, payments, opening balances and running balance
- Total receivable across all clients on the home screen
- Products with box specs, photos, stock levels and low-stock alerts

**App**
- Google sign-in, with each account's data kept separate
- Light, dark or system theme
- Free plan with monthly limits; Pro subscription through Google Play

## Built with

| Area | Tech |
|---|---|
| App | Flutter (Dart), Material 3 |
| Sign-in | Firebase Authentication, Google Sign-In |
| Cloud | Cloud Firestore with rules that only let usage counters go up |
| Subscriptions | Google Play Billing through RevenueCat |
| Documents | On-device PDF generation, Android share sheet, WhatsApp deep links |
| Quality | 110+ automated tests, including every screen rendered in light and dark mode |

## Status

- [x] Rate calculator, products and stock
- [x] Quotes with PDF and WhatsApp sharing
- [x] Orders and dispatch tracking
- [x] Client ledger and receivables
- [x] Dark mode
- [x] Subscriptions
- [ ] Public release on Google Play
- [ ] Cloud backup and multi-device sync
- [ ] Staff accounts

## Licence

Copyright © 2026. All rights reserved. See [LICENSE](LICENSE).
The screenshots and text in this repository may not be copied or reused without permission.
