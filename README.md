# Google Sheets Phone Validator — Tomba add-on

> Validate a whole column of phone numbers inside Google Sheets. The **Phone Validator** of the official [Tomba add-on](https://tomba.io/sheets) checks validity, line type and carrier and returns each number in national, international, E.164 and RFC3966 formats — clean your phone data without leaving the sheet.

[![Google Workspace Marketplace](https://img.shields.io/badge/Google%20Workspace-Marketplace-34A853?logo=google&logoColor=white)](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
[![Tomba for Sheets](https://img.shields.io/badge/Tomba-Google%20Sheets-1853db?logo=googlesheets&logoColor=white)](https://tomba.io/sheets)
[![License: MIT](https://img.shields.io/badge/License-MIT-1853db.svg)](LICENSE)

![Google Sheets Phone Validator — Tomba add-on](docs/social-preview.png)

> 📞 **Bulk Phone Validator is a premium feature.** Account creation is free, but validating numbers in bulk requires a paid Tomba plan — see [pricing](https://tomba.io/pricing).

## Why

Bad numbers waste your dialer's time. Select your phone column, run the Phone Validator tab, and Tomba marks each number valid or invalid with carrier, line type, region and proper formatting — your call list is clean before you start.

## ✨ Features

- **Validity check** — each number marked valid / invalid, reachable and correctly formatted.
- **Line type** — mobile, landline or VoIP detection per row.
- **Carrier & location** — carrier identification plus country, region and timezone.
- **Every format** — national, international, E.164 and RFC3966 returned for each number.
- **Best-time-to-call** — automatic timezone detection alongside each number.

## 🆓 Free to get started

The Tomba add-on is **free to install** from the Google Workspace Marketplace, and a free Tomba account includes **25 searches + 50 verifications per month** — **no credit card required**.

1. Install the add-on from the **[Google Workspace Marketplace](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)**.
2. Create a free account at **[https://app.tomba.io](https://app.tomba.io/auth/register)** — no card needed.
3. Copy your **API Key** from the dashboard into the add-on settings.

## 🔌 Install the Tomba add-on

Two ways:

- **From the Marketplace:** [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841) → **Install**.
- **From Google Sheets:** open any sheet → **Extensions → Add-ons → Get add-ons**, search **Tomba**, and install.

> Product page: **[https://tomba.io/sheets](https://tomba.io/sheets)** · Help center: **[https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)**

## 🔑 Connect your Tomba account

Open **Extensions → Tomba → Open**, paste your **API Key** from the [dashboard](https://app.tomba.io), and you're connected. The add-on stores it securely per spreadsheet.

## 🧩 Use Phone Validator in Google Sheets

1. Open **Extensions → Tomba → Open**, then go to the **Phone Validator** tab.
2. Select the column that contains your **phone numbers**.
3. Click **Validate phone numbers** — validity, carrier, line type and formats fill new columns.

## 📤 Columns you get back

| Field | Description |
|-------|-------------|
| `valid` | whether the number is valid / reachable |
| `line_type` | mobile / landline / voip |
| `carrier / country / region` | carrier + location |
| `e164 / international / national / rfc3966` | format variants |
| `timezone` | detected timezone |

## 📷 Screenshots

See the **Phone Validator** tab in action in the [Tomba Google Sheets add-on help center](https://help.tomba.io/en/extensions/google-sheets-add-on/).

## 🔗 Links

- 🟩 Google Workspace Marketplace — [https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841](https://workspace.google.com/marketplace/app/tomba_email_extractor_email_finder_plus/915979967841)
- 📊 Tomba for Google Sheets — [https://tomba.io/sheets](https://tomba.io/sheets)
- 📖 Add-on help center — [https://help.tomba.io/en/extensions/google-sheets-add-on/](https://help.tomba.io/en/extensions/google-sheets-add-on/)
- 📚 Tomba API docs — [https://docs.tomba.io](https://docs.tomba.io)
- 💳 Pricing — [https://tomba.io/pricing](https://tomba.io/pricing)
- 🆓 Get a free API key — [https://app.tomba.io/auth/register](https://app.tomba.io/auth/register)
- 🌐 Tomba — [https://tomba.io](https://tomba.io)

<!-- keywords: google sheets phone validator, validate phone numbers google sheets, phone number validation spreadsheet, bulk phone validation sheets, tomba google sheets -->

## License

[MIT](LICENSE) © [Tomba Technology Web Service LLP](https://tomba.io)
