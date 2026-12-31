# तराना · Tarana Guard

**हर रिकॉर्ड का अपना ठिकाना**: one record vault that also watches your payments.

Built by **Syntax Sages** for The CodeSolstice (Theme: Wildcard).

[Live prototype](https://tarana-record.vercel.app) · [Demo video](https://drive.google.com/file/d/12yKlrTgch0fd9pCOFbs-vV83EIU5-bh9/view?usp=sharing) · [Presentation](Tarana_Guard_Syntax_Sages.pdf)

> Tarana Guard is a prototype. Bank messages and transactions are simulated.

## The problem

Records are kept in one place and payment alerts arrive in another, so unwanted AutoPays, wrong amounts, price rises and tiny test debits can slip by.

## What it does

- **AutoPay Watch:** checks each debit against the payments you expect.
- **Risk rules:** looks for duplicates, bursts and unusual payments, and scores risk from 0 to 100 (Safe, Review, High risk).
- **Clear alerts:** every alert states its reason.
- **Bank report draft:** drafts a message to your bank and points you to the 1930 cyber fraud helpline.
- **Record vault:** documents, invoices, products and subscriptions, with renewal reminders, a dashboard, search and filters.

## Try it

1. Open the [live prototype](https://tarana-record.vercel.app).
2. Add an AutoPay in DemoPay.
3. Cancel it, then tap **Receive bank SMS**.
4. See the alert and its reason, then choose **Report fraud**.

## How it works

`Simulated bank SMS → autopay.js (debit checks) + fraud.js (risk rules) → risk level and alert → bank report draft`

It runs in the browser with no API. Data is kept in `localStorage` and `sessionStorage`.

## Tech stack

HTML, CSS, JavaScript, SVG · Figma · VS Code and GitHub · Vercel

## Roadmap

- Machine learning on each user's spending pattern
- Consent-based bank and email links
- OCR auto-fill, real notifications, a mobile app and regional languages
- Database, secure login and encrypted storage

## Team

| Member | Role |
| --- | --- |
| Ananya Sharma | UI/UX and frontend |
| Akshika Trar | Research and testing |
| Ananya Dahiya | Logic and deployment |
| Bhavya Aggarwal | UI/UX design |
