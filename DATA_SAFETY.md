# Play Console — Data safety draft (Gift Ledger, formerly Katnala Book)

Use this when filling Data safety. Confirm against the live build before submit.

## Data collected

| Type | Collected | Shared with third parties | Required | Purpose |
|---|---|---|---|---|
| Name | Yes | No (Firebase if sync on; Gemini when AI Chat is used) | Yes for account | App functionality |
| Phone number | Yes | Same | Optional | App functionality |
| Other user content (gift notes, AI Chat questions) | Yes | Gemini when AI Chat is used; Firebase if sync on | Optional | App functionality |
| Photos (ledger pages) | Only when Scan is used | Gemini, to read the page | Optional | App functionality |
| Financial info (gift cash amounts) | Yes | Firebase if sync on; Gemini when AI Chat is used | Yes for ledger | App functionality |
| App activity | Notifications / language prefs | No | Optional | App functionality |
| Crash logs / diagnostics | Yes (Firebase Crashlytics) | No (Google as service provider) | Collected automatically | Analytics: app stability |
| Device or other IDs | Notification token (Firebase Cloud Messaging) | No | Optional | App functionality |

Firebase and Gemini (reached through Firebase AI Logic) process this data for the app as service
providers. Voice was removed from AI Chat, so no audio is collected. The app is free: no ads, no in-app purchases.

## Security

- Data encrypted in transit (HTTPS to Firebase / Gemini)
- Users can request deletion: https://nareshnalla.github.io/katnala-book-legal/delete-account.html

## Privacy policy URL

https://nareshnalla.github.io/katnala-book-legal/privacy.html

Fallback until GitHub Pages is on:

https://nareshnalla.github.io/katnala-book-legal/
or
https://github.com/NareshNalla/katnala-book-legal/blob/main/privacy.html
