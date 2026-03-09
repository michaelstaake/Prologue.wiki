Requires version 0.2.10 or above!

## Reverse Proxy Setup (NGINX -> Apache/LAMP)
If Prologue runs behind a reverse proxy, configure trusted proxy headers so generated asset URLs use the same public origin as the page.

- Keep `APP_URL` set to your public URL when possible. This is the most predictable option.
- If you need dynamic host/scheme detection through a proxy, set:
	- `APP_TRUST_PROXY=1`
	- `APP_TRUSTED_PROXIES=<comma-separated proxy IPs or CIDRs>`

Example:

```env
APP_TRUST_PROXY=1
APP_TRUSTED_PROXIES=127.0.0.1,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
```

Your reverse proxy should forward and overwrite these headers to the backend:

- `X-Forwarded-Proto`
- `X-Forwarded-Host`
- `X-Forwarded-Port`

If these are missing or untrusted, Prologue falls back to direct backend request values.

Tip: Browser console CSP errors like `script-src 'self'` blocking local assets usually mean page origin and generated asset origin do not match.