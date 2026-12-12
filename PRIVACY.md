# BuyWise Privacy Policy

**Effective Date**: December 2026  
**Version**: 1.0.0

## Plain-Language Summary

BuyWise is designed so your shopping habits stay exclusively on your own device:

- **Zero network traffic**: BuyWise v1 makes **no network requests** of any kind. There are no accounts, no cloud servers, no analytics, no telemetry, no crash reporters, no remote fonts, and no affiliate links.
- **Data is never sold, shared, or used for advertising**: Because your data never leaves your browser, BuyWise cannot and does not sell, share, broker, or transfer any user data to third parties.
- **Minimal local storage**: BuyWise stores only what is needed to compute your local price history, detect repeated impulse views, track cool-off reminders, and record regret check-ins you submit.
- **Full user control**: You can inspect everything BuyWise stores on the *"What BuyWise Stores"* screen, export your data to CSV/JSON, optionally encrypt local records with a passphrase, or permanently delete all data in one click.

## What BuyWise Never Collects or Reads

BuyWise never reads, accesses, or stores:
- Passwords, login credentials, or authentication tokens
- Payment card numbers, bank details, or billing/shipping addresses
- Phone numbers, email addresses, or order/invoice IDs
- Browser cookies, browsing history outside allowlisted shopping pages, or full page HTML

Tracking query parameters (such as `utm_*`, `ref`, `fbclid`, `gclid`, `tag`) are stripped from URLs before any local storage, and products are keyed using a one-way SHA-256 hash of `site + product ID / canonical URL`.

## Data Inventory

See [docs/DATA_INVENTORY.md](docs/DATA_INVENTORY.md) for the complete table of every locally stored field, its purpose, storage location, and retention period.

## Retention and Deletion

- **Auto-pruning**: Raw price observations older than 12 months (configurable) are automatically pruned.
- **One-click deletion**: Clicking **Delete All Data** in BuyWise Settings permanently erases all records from both `chrome.storage.local` and IndexedDB.
- **Uninstalling**: Uninstalling BuyWise from your browser automatically removes all extension storage.

## Optional Encryption at Rest

You may enable **"Protect my data"** in Settings to encrypt IndexedDB records with AES-256-GCM using a key derived from your passphrase (PBKDF2-SHA256, 600,000 iterations). Your passphrase and derived key are never written to disk and are cleared when the browser closes or after your configured idle timeout.

## Contact

For privacy questions or reports, see [SECURITY.md](SECURITY.md).
