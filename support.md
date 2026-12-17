---
title: Support
---

# QR Toolkit Pro Support

QR Toolkit Pro is an offline-first QR code and barcode toolkit for iPhone. This page answers common questions. If you still need help, open an issue on our [support tracker](https://github.com/sddzlsc/qr-toolkit-pro-release/issues).

## Getting started

1. Open the **Scan** tab to scan with the camera, choose **Scan from image**, or add content manually.
2. Open **Create** to make and save a QR code or barcode.
3. Open **Bulk** to turn a spreadsheet into QR codes or to count a batch of scans.
4. Find saved items in **Library**; manage privacy and local data in **Settings**.

## Scanning tips

- Hold the phone steady and keep the whole code inside the viewfinder.
- Increase screen brightness or use the flashlight in low light.
- For image scanning, choose a sharp photo or screenshot where the code is clearly visible.
- If a damaged or glossy code will not read, try cleaning the screen, changing the angle or scanning from the original image.
- Camera access can be changed in iPhone **Settings → Apps → QR Toolkit Pro** (the exact menu name varies by iOS version).

The iOS Simulator has no camera; use **Scan from image** there. On a physical iPhone, all supported camera formats can also be read from images.

## Bulk QR from Excel or CSV

- Supported files: CSV, TSV and XLSX. For XLSX, the first worksheet is read.
- Up to 1,000 data rows can be processed per export. Empty rows are skipped.
- Choose which column contains the QR content. You can optionally choose a label column and use `{name}` and `{index}` in the file-name template.
- Pro exports a ZIP containing `codes/*.png` and `manifest.csv`. Free users can import, map and preview the job.
- The Excel file is read entirely on your iPhone; nothing is uploaded.

## Batch scanning and counting

Batch scanning is a Pro feature. From **Bulk → Collect & count**, tap **Scan next code** and keep scanning. Repeated codes are detected automatically and increase the count. Use **Add from photo** for images containing codes, then **Export CSV** for a spreadsheet-ready list with format, code, count and timestamps.

The current batch session is saved on the device. **Clear** removes that session after confirmation.

## Pro and purchases

- QR Toolkit Pro is a **one-time, non-consumable purchase** — there is no subscription.
- Pro includes unlimited history, bulk QR generation, batch counting, CSV/ZIP exports, extended barcode generators and QR colour/logo styling.
- If you reinstall the app or use another device with the same Apple ID, tap **Restore purchase** on the Pro screen or in Settings.
- Refunds are handled by Apple: use your Apple purchase history or [Apple's refund page](https://reportaproblem.apple.com/).
- The price displayed before purchase is the price charged by the App Store in your local currency.

## Privacy and offline use

Core scanning, generation, history, bulk processing and export work on-device without an account. The app contains no analytics, advertising or third-party tracking SDKs. Optional App Store purchases need a connection, and links you choose to open may load online content. See the [Privacy Policy](privacy.html).

## Languages

The app interface follows your iPhone language. It is localized for all 50 languages offered by App Store Connect, including right-to-left layouts for Arabic, Hebrew and Urdu. Store listing text and screenshots are localized too.

## Data and reset

Open **Settings → Erase all local data** to delete saved codes, generated images and batch counts. This does not cancel or remove your App Store purchase, which stays with your Apple ID.

## Contact us

Please open a public issue at:

<https://github.com/sddzlsc/qr-toolkit-pro-release/issues>

Include your iPhone model, iOS version, app version and the steps to reproduce a problem. **Do not include passwords, scanned codes containing personal data, purchase receipts or other sensitive information in a public issue.**
