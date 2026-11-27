# Digi Parichay QR

A small, fully offline web application that turns your contact details into a **vCard QR code**.
When a phone scans the QR code, it opens the contact ready to save — name, company, numbers,
email, website and professional membership are all pre-filled.

## How to open
1. Open `index.html` in any modern browser (double-click it, or drag it into the browser window).
2. No internet connection, install, or server is needed. The folder is self-contained.

## Features
- **Live phone preview** — shows exactly what the card will look like to the person scanning.
- **Indian phone numbers by default** — see the rules below; the normalised number is shown
  live under each phone field before you generate.
- **Profile photo** — optional; it is embedded in the contact when it is small enough to keep
  the QR code scannable.
- **Save Details** — stores your entered values in the browser (localStorage) so they are
  restored next time you open the app.
- **Generate QR Code** — draws the vCard as a QR code (error-correction level M).
- **Download QR** — saves the QR as a PNG for printing or sharing.
- **Download .vcf** — saves the standard contact file directly.

## Phone number rules
| You type                              | Stored as                          | Why |
|---------------------------------------|------------------------------------|-----|
| `98765 43210`                         | `+919876543210`                    | 10 digits → Indian, +91 added |
| `098765 43210`                        | `+919876543210`                    | Leading 0 (local format) stripped, +91 added |
| `011 2345 6789`                       | `+911123456789`                    | Landline with leading 0 |
| `9198765 43210`                       | `+919876543210`                    | 91 prefix recognised |
| `0091 98765 43210`                    | `+919876543210`                    | International 00 prefix → + |
| `+49 151 23456789`                    | `+4915123456789`                   | Explicit country code kept as-is |
| `14155550100`                         | `+14155550100`                     | 11+ digits without 0/91 → treated as country code included |

All stored numbers use the international E.164 format, which is what phones expect for
reliable dialling.

## Folder contents
- `index.html` — the application (all logic is in this file).
- `lib/qrcode.min.js` — the QR encoder library (loaded locally, no CDN).