## Web Push Setup (0.2.6+)
- Set `PUSH_VAPID_PUBLIC_KEY` to your Base64URL VAPID public key.
- Set `PUSH_VAPID_PRIVATE_KEY` to your PEM-encoded EC private key (`BEGIN EC PRIVATE KEY` format).
- Optionally set `PUSH_VAPID_SUBJECT` (example: `mailto:admin@example.com`).
- Enable `Web push notifications` in user settings after granting browser notification permission.