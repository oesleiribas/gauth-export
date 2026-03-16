# GAuth-Export: Google Authenticator OTP Migrator

A privacy-first, client-side tool to convert Google Authenticator's proprietary export format into standard `otpauth` QR codes compatible with YubiKey, Bitwarden, and other authenticators.

## 🚀 The Problem
Google Authenticator uses a unique protocol (`otpauth-migration://`) for exporting accounts. This format is not natively understood by hardware security keys (like **YubiKey**) or many third-party TOTP applications. Users often find themselves "locked in" or forced to manually disable and re-enable 2FA on every single account to switch apps.

## ✅ The Solution
**GAuth-Export** acts as a bridge. It runs entirely in your web browser to:
1. Decode the Google Authenticator "Export" QR code.
2. Extract the individual account secrets (using Protobuf).
3. Generate standard, individual QR codes that any authenticator can read.

---

## 🔒 Security & Privacy (Read First!)
This tool was built with a **security-first** mindset:
* **100% Client-Side:** No data is ever uploaded to a server. All processing, decoding, and QR generation happen in your browser's memory.
* **No Persistence:** Once you refresh the page or close the tab, all sensitive data is permanently wiped from the browser's RAM.
* **Air-Gap Friendly:** You can (and should) download this repository and run it on a machine **disconnected from the internet**.
* **Open Source:** Auditable code with no hidden trackers or analytics.

---

## 🛠️ Installation & Usage

### Method A: Local Usage (Recommended)
1.  **Clone or Download** this repository.
2.  Ensure your folder structure looks like this:
    ```text
    /
    ├── index.html
    ├── assets/
    │   └── js/
    │       └── vendor/
    │           ├── html5-qrcode.min.js
    │           ├── protobuf.min.js
    │           └── qrcode.min.js
    └── README.md
    ```
3.  Open `index.html` in any modern web browser.

### Steps to Migrate:
1.  Open the **Google Authenticator** app on your phone.
2.  Tap the menu icon → **Transfer accounts** → **Export accounts**.
3.  Select the accounts (tip: select 2 at a time for easier scanning).
4.  Point your computer's camera at the QR code displayed on your phone.
5.  Scan the newly generated, individual QR codes with your **Yubico Authenticator** or new OTP app.
6.  Click **"Scan Another QR Code"** to clear memory and process the next batch.

---

### Example
![Interface Preview](./assets/images/screenshot.png)

## 📦 Built With
* [html5-qrcode](https://github.com/mebjas/html5-qrcode) - Cross-platform QR code scanning.
* [protobuf.js](https://github.com/protobufjs/protobuf.js) - Decoding Google's binary data format.
* [qrcodejs](https://github.com/davidshimjs/qrcodejs) - Generating the standard QR codes.

---

## 🔍 Similar Projects & Inspiration

This project was inspired by and built upon the collective knowledge of the open-source community. If this tool doesn't meet your specific needs (e.g., you need a CLI or a Python-based solution), check out these excellent alternatives:

* [extract_otp_secrets](https://github.com/scito/extract_otp_secrets) - A comprehensive Python script to extract secrets from Google Authenticator backups.
* [google-authenticator-export-decoder](https://github.com/junedkhatri31/google-authenticator-export-decoder) - A web-based tool for decoding migration URLs.
* [google-authenticator-exporter](https://github.com/yehudah/google-authenticator-exporter) - A similar web implementation for OTP export.
* [GoogleAuthExporter](https://github.com/rmp135/GoogleAuthExporter) - Tooling for extracting and converting Google Auth secrets.
* [otp_export](https://github.com/qistoph/otp_export) - A Go-based utility to decode migration payloads.
* [google-authenticator-exporter (Amirkabiri)](https://github.com/amirkabiri/google-authenticator-exporter) - Browser-based migration tool.
* [GoogleAuthExtractor](https://github.com/Zaphkiel-Ivanovna/GoogleAuthExtractor) - Desktop utility for OTP extraction.
* [google-authenticator-exporter (Krissrex)](https://github.com/krissrex/google-authenticator-exporter) - Another robust web alternative.

Special thanks to all the developers above for their work on reverse-engineering the `MigrationPayload` protobuf format.

## ⚖️ License
This project is licensed under the **MIT License**. See the `LICENSE` file for details.

---

## 🤝 Contributing
Found a bug or want to improve the UI? Feel free to open an issue or submit a pull request!