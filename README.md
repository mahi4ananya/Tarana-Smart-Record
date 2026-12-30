# तराना (Tarana)

**हर रिकॉर्ड का अपना ठिकाना** (a place for every record)

**Team:** Syntax Sages  
**Theme:** Wildcard

## Overview

Tarana is a web-based demo vault for keeping records in one place. It includes **Tarana Guard**, a simulated AutoPay and bank SMS walkthrough.

## Features

- Animated vault entry built with original SVG and CSS, with a skip option and reduced-motion support
- Demo login leading to an Overview page
- Filters, search and document previews
- Product shelf and passport downloads using example records
- Add new demo records during a browser session
- Optional document attachment, available only while the current page is open
- Tarana Guard: add AutoPays in DemoPay and receive simulated bank SMS messages

## Tech Stack

- HTML, CSS, JavaScript
- SVG for the vault animation
- Browser session storage for demo records

## How to Run

1. Clone this repository, or download it as a ZIP and extract it.
2. Open `index.html` in a current browser.
3. Click **UNLOCK YOUR VAULT**.
4. Enter any valid email address and a demo password to see Overview.

If your browser blocks storage for file URLs, run a local server from the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Trying Tarana Guard

1. Open **GUARD**.
2. Add AutoPays in **DemoPay**.
3. Click **Receive bank SMS**.

All messages are simulated.

## Privacy and Demo Limits

- This is a demo. Please use sample information only.
- No credential, file, reminder notification or payment information is sent to a server.
- Closing the tab ends the demo session.
