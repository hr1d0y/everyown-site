# EveryOwn Privacy Policy

*Last updated: August 19, 2026*

EveryOwn is a personal manager for your assets, documents, lending records, notes, and reminders. It is built so that your data belongs to you. This policy explains exactly what the app does with information, in plain language.

## The short version

Everything you put into EveryOwn is stored on your device, encrypted. Nothing leaves your phone unless you turn on one of two optional features: **Cloud Backup** (sign in with Google) or **anonymous usage statistics** (a separate opt-in). We cannot read your cloud backups. We do not sell data, show ads, or use third-party analytics or tracking.

## Data stored on your device

Everything you enter — assets, photos, documents, lending records, money records, personal records, notes, people, bills, maintenance logs, and reminders — is stored in an encrypted database on your device, protected by your PIN or biometrics. Optional features like text recognition (OCR) and document scanning run on your device. We have no access to any of it.

If you never sign in, EveryOwn makes no network connections carrying your data.

## Cloud Backup (optional)

If you sign in with Google, EveryOwn backs up your vault to our servers so you can restore it on another device. This works as follows:

- **Your vault is encrypted on your device before upload.** The encryption key is generated on your device and stored in your own Google account's hidden app storage (Google Drive appDataFolder). Our servers store only encrypted data they cannot decrypt. We cannot read your assets, documents, photos, or any vault contents — this is enforced by architecture, not policy.
- **What we can see:** your Google account email, when backups happen, their sizes, approximate item counts, and device names you choose. We cannot see what any item is.
- **Where it lives:** encrypted backups are stored with our infrastructure providers (currently a PostgreSQL database and Cloudflare R2 object storage). Your last 10 backups are kept; older ones are automatically deleted.
- **Deleting your data:** you can delete all cloud data from within the app at any time. Deletion is immediate and the app gives you a deletion receipt. You can also close your account entirely, which additionally revokes all sign-in tokens.
- **If you lose access:** because we cannot read your key, we also cannot recover your data if you lose both your Google account and your recovery key file. This is a deliberate design choice.

## Anonymous usage statistics (optional, off by default)

If you opt in, EveryOwn sends anonymous event counts — for example, "an asset was created" or "a backup completed." These contain **no content**: no names, values, text, or photos, ever. They use a random identifier generated on your device that is not linked to your Google account, by design, so usage statistics cannot be connected to any person even by us. You can turn this off at any time in settings.

## What EveryOwn never does

- No advertising, no ad identifiers
- No sale or sharing of data with data brokers
- No third-party analytics or tracking SDKs
- No reading of your vault contents, on-device or in the cloud

## Permissions

EveryOwn requests permissions only for features you use: camera (photos, scanning, barcodes), contacts (one-time import you trigger; never synced), notifications (reminders), and biometrics (app lock). Network access is used only for Cloud Backup and opt-in statistics.

## Children

EveryOwn is not directed at children under 13 and does not knowingly collect information from them.

## Changes

If this policy changes, the updated version will be posted at this address with a new date. Material changes to how Cloud Backup works will be announced in the app.

## Contact

Questions or requests: **gazi.rasel.amin@gmail.com**
