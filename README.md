# PackMate

**The pocket office for corrugated box makers: price a box, send the quote, track the order, collect the money.**

[![Download APK](https://img.shields.io/badge/Download-APK%201.3.0-FF6B35?style=for-the-badge&logo=android&logoColor=white)](https://github.com/amhirdaykapil/packmate/releases/latest)
![Platform](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Built with Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Status](https://img.shields.io/badge/status-closed%20beta-09332C?style=for-the-badge)

<p>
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

<sub>All screenshots use sample data.</sub>

> **This repository is a showcase.** It holds this README, screenshots and app releases. The source code is private.

---

## Contents

- [The problem](#the-problem)
- [Who it's for](#whos-it-for)
- [Download and install](#download-and-install)
- [How a job flows through PackMate](#how-a-job-flows-through-packmate)
- [Features in detail](#features-in-detail)
- [Plans](#plans)
- [How it's built](#how-its-built)
- [Your data](#your-data)
- [Quality](#quality)
- [Releases](#releases)
- [Roadmap](#roadmap)
- [FAQ](#faq)
- [Licence](#licence)

---

## The problem

A small corrugated box unit gets enquiries all day: *"Rate for 5 ply, 12 × 8 × 6, 2,000 pieces?"*

Answering one properly takes a page of working for every enquiry, and then the quotation still has to be typed by hand.

After the order comes the rest of the paperwork: which jobs are in production, what is going out today, how much stock is left, and which party still owes money. Most of this lives in a calculator, a diary and WhatsApp chats.

**PackMate puts the whole loop on the owner's phone**, from the first rate to the final payment.

## Who it's for

- Owners and managers of corrugated box and carton manufacturing units
- Sales staff who quote rates to buyers on the phone or WhatsApp
- Small packaging traders who need quick, consistent rates and a simple party ledger

The app speaks the trade's language: ply, flute, GSM, reel, cut size, party, dues and dispatch.

## Download and install

**[Download the latest APK](https://github.com/amhirdaykapil/packmate/releases/latest)** (Android 7.0 or newer).

1. Open the release on your Android phone and tap `PackMate-1.3.0.apk`.
2. Open the downloaded file. If Android asks, allow your browser or file manager to install unknown apps.
3. Sign in with your Google account.
4. Set your die machine size and usual costs once in **Settings**, then start calculating.

Each release lists a SHA-256 fingerprint, so you can check the file you downloaded is the original.

> This is a test build. When PackMate reaches the Play Store, uninstall this version first, then install it from Play.

## How a job flows through PackMate

```mermaid
flowchart LR
    A[Buyer enquiry] --> B[Rate calculator]
    B --> C[Save as product]
    C --> D[Quotation]
    D -->|PDF or WhatsApp| E[Buyer]
    E -->|Accepts| F[Order]
    F --> G[In production]
    G --> H[Ready]
    H --> I[Dispatched]
    I --> J[Delivered]
    I -->|Bill| K[Party ledger]
    K --> L[Payment received]
```

Every step reuses what came before: the calculated rate becomes a product, the product becomes a quote line, the accepted quote becomes an order, and the dispatched order becomes a bill in the party's ledger.

## Features in detail

### Rate calculator

The heart of the app. Enter the box size and the paper, and get a defensible rate per box in seconds.

- **10 box styles**, including regular slotted, self-locking bottom, full overlap, auto-lock bottom, 1-2-3 bottom, pizza tray and mailer box.
- **Fits your machine:** takes your own die machine size into account.
- **Reel planning:** suggests a reel from the sizes you stock.
- **Ply by ply:** set the GSM of every layer for 3, 5 or 7 ply.
- **Full costing:** paper, labour, power and other costs per box, then your margin and GST.
- **One-tap next steps:** save the result as a product, or turn it straight into a quotation.

Your machine, reels and usual costs are saved once in Settings, so a new rate takes seconds.

### Quotations

- Build a quote from saved products or custom lines, with quantity, rate and GST for each line.
- GST can be shown separately or left as "GST extra".
- **Branded PDF:** your business name, logo, GSTIN, address, terms and a signature block with the owner's name.
- **Share anywhere:** send the PDF through the Android share sheet, or open the buyer's WhatsApp chat with a ready-written summary.
- **Quote history:** every quote is saved and marked as draft, sent, accepted, lost or ordered, with a validity date. The list shows open value and your win rate.
- Edit, duplicate or delete any quote.

### Orders

- Turn an accepted quote into an order in one tap, or start a new order directly.
- Track each order from **Confirmed** to **In production**, **Ready**, **Dispatched** and **Delivered**, with the date of each step.
- Set a delivery date and see overdue orders.
- **Stock follows the order:** boxes come out of stock when the order is dispatched, and go back if it is cancelled.
- **Billing on dispatch:** optionally add the order total to the party's dues in one step.
- Send the buyer a WhatsApp status update for any step.

### Parties (clients) and dues

- Party profile with contact person, phone, WhatsApp, GSTIN, billing and shipping addresses.
- **Ledger** of opening balance, bills and payments, with a running balance after every entry.
- Record payments or add bills from the party's page. Long-press an entry to delete it.
- **Total receivable** across all parties on the home screen, so you always know who to chase.
- Each party's quotes and orders are one tap away.

### Products and stock

- Product catalogue with box style, size, ply, layer GSM, costing and selling price.
- **Product photos** from the camera or gallery.
- Opening stock, current stock and minimum stock, with **low-stock alerts** on the home screen.
- Products can be linked to the parties who buy them.

### Business profile

- Business name, owner name, phone, email, GSTIN, address, default terms and logo.
- Everything here appears automatically on quotation PDFs and WhatsApp messages.
- Owner photo for the profile.

### Look and feel

- Light, dark, or follow the phone's setting.
- Designed for one-handed use on the shop floor: big touch targets, numbers that line up, and the keyboard's tick moving to the next field.

## Plans

| | Free | Pro |
|---|---|---|
| Rate calculations | 3 a month | Unlimited |
| New products, parties and quotes | 3 of each a month | Unlimited |
| Orders and dispatch tracking | | ✓ |
| Your logo on quotation PDFs | | ✓ |
| "Made with PackMate" mark on PDFs | Yes | No |

- Free uses reset on the 1st of every month.
- Pro is a Google Play subscription, monthly or yearly, with a free trial. It follows your Google account to a new phone, and **Restore purchase** brings it back after a reinstall.
- Plans go live with the Play Store release. Current test builds have no limits.

## How it's built

```mermaid
flowchart TB
    subgraph Phone[Android phone]
        UI[Flutter app]
        Store[(On-device storage,<br/>separate per account)]
        PDF[PDF generator]
        UI --> Store
        UI --> PDF
    end
    UI -->|Sign-in| Auth[Firebase Authentication]
    UI -->|Monthly usage counts| FS[(Cloud Firestore)]
    UI -->|Subscription status| RC[RevenueCat]
    RC --> Play[Google Play Billing]
    PDF -->|Share sheet| WA[WhatsApp and other apps]
```

| Area | Technology |
|---|---|
| App | Flutter and Dart, Material 3, custom light and dark palette |
| Sign-in | Firebase Authentication with Google Sign-In |
| Business data | Stored on the phone, kept separate for each signed-in account |
| Free-plan limits | Cloud Firestore |
| Subscriptions | Google Play Billing through RevenueCat |
| Documents | PDFs generated on the phone, shared through Android's share sheet and WhatsApp links |

## Your data

- **Business records stay on your phone:** parties, ledgers, products, stock, quotes and orders are not uploaded.
- **What goes online:** your Google sign-in (Firebase), monthly free-plan usage counts (Firestore), and, once subscriptions are live, your subscription status (Google Play and RevenueCat).
- Photos and logos are copied into the app's private folder on the phone.
- Signing out and signing in with another Google account shows that account's own data only.

## Quality

- 110+ automated tests covering the rate maths, products, ledger balances, quotes, orders, stock movements, theme switching and plan limits.
- Every screen is opened in both light and dark mode at phone size in the tests, so layout overflows and unreadable colours are caught before a release.
- Each release is checked on a real Android phone.

## Releases

| Version | Highlights |
|---|---|
| **1.3.0** | Free and Pro plans, product photos, owner name and photo, layout fixes, dark-mode fixes |
| 1.2.0 | Dark mode, redesigned splash and branding, invoices from the party page |
| 1.0.0 | Rate calculator, products, parties and ledger, quotations with PDF and WhatsApp, orders |

Download builds from [Releases](https://github.com/amhirdaykapil/packmate/releases).

## Roadmap

- [x] Rate calculator for 10 box styles
- [x] Products, stock and low-stock alerts
- [x] Quotations with PDF and WhatsApp
- [x] Orders and dispatch tracking
- [x] Party ledger and receivables
- [x] Dark mode
- [x] Free and Pro plans
- [ ] Release on Google Play
- [ ] Payment reminders to parties on WhatsApp
- [ ] Cloud backup and use on more than one phone
- [ ] Staff logins
- [ ] Excel export of ledgers and orders
- [ ] GST invoice format

## FAQ

**Is the rate calculation exact?**
Results depend on the GSM, costs and margin you enter, so set your real values in Settings.

**Does it work offline?**
Yes. Everything except sign-in and the plan checks works without internet. Shared PDFs and WhatsApp messages go out when you have a connection.

**Can I move my data to a new phone?**
Not yet. Business data is stored on the phone; cloud backup is on the roadmap.

**Is the source code available?**
No. This repository is a showcase and download page only.

**I found a bug or want a feature.**
Open an [issue](https://github.com/amhirdaykapil/packmate/issues) with your phone model and the steps to reproduce it.

## Licence

Copyright © 2026. All rights reserved. See [LICENSE](LICENSE).

You may install the released APK to try the app. Copying, redistributing, modifying or reverse engineering it, or reusing the screenshots and text, is not allowed without permission.
