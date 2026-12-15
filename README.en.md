# Cloudflare Tunnel Panel (Hardened Fork)

[中文](README.md)

## Screenshot

![Panel dashboard example](images/example.jpg)

## Origin

This code is a modified version of the open-source project [eooce/Cloudflare-Tunnel-Panel](https://github.com/eooce/Cloudflare-Tunnel-Panel). It is not an official upstream release.

- Upstream repository: `eooce/Cloudflare-Tunnel-Panel`
- Upstream base commit: `8e8f7da4f2eed5df0e89f85ff7f535208f515600` (2026-11-08)
- Upstream license: GNU General Public License v3.0 (GPL-3.0), full text in `LICENSE`
- Modified: 2026-12-15
- Purpose: fix a session-forgery vulnerability in the upstream version, and add login rate limiting, credential encryption at rest, confirmation for destructive actions, origin health probing, and config export

All upstream features are kept: multi-account Cloudflare Tunnel management, create/edit/delete tunnels, multi-route management, automatic DNS records, view/rotate tunnel tokens, Telegram up/down alerts, dashboard, light/dark themes, and PWA.

> Do not overwrite this code with the latest upstream code and deploy it directly. First check whether upstream has fixed item 1 below, otherwise the session-forgery vulnerability comes back.

## What was improved

### 1. Fixed forgeable login sessions (critical)

The upstream `_worker.js` hard-coded a public `SESSION_SECRET` in its config section, and the in-code defaults overrode environment variables set in the Cloudflare dashboard. Anyone could read the signing secret from GitHub, forge a login cookie, bypass the panel password, and then read tunnel tokens, delete tunnels, and modify DNS.

This fork:

- Removes the hard-coded `SESSION_SECRET`; it defaults to empty in code
- Environment variables / Worker Secrets take precedence; in-code config only fills gaps
- A random `SESSION_SECRET` is generated at deploy time and stored as a Worker Secret

### 2. Login rate limiting and lockout

- 5 failed logins from the same IP within 15 minutes lock that IP out for 15 minutes
- Failure counters are stored in D1/KV
- Minimum panel password length raised from 6 to 12 characters
- Session lifetime shortened from 7 days to 3 days
- API checks the request origin; responses carry `nosniff`, frame-denial, and `Referrer-Policy` headers

### 3. Credentials encrypted at rest in D1/KV

Upstream stored additional accounts' Cloudflare API tokens and the Telegram bot token in D1/KV as plain text.

This fork encrypts them with AES-GCM before storing, with a key derived from `SESSION_SECRET` (or the panel password if unset). Legacy plain-text values are migrated to ciphertext on first read.

Note: rotating `SESSION_SECRET` makes old ciphertext undecryptable; additional account tokens and the Telegram bot token saved in the panel must be re-entered.

### 4. Confirmation for destructive actions

Deleting a tunnel or rotating its token requires typing the full tunnel name; the API enforces this, a confirm click alone is not enough. The UI prompts for the tunnel name on delete and token refresh.

### 5. Origin health probing

A "Probe" button was added. A tunnel status of `healthy` only means cloudflared is connected to Cloudflare, not that the local service works. Probing sends a real HTTPS request to each public hostname of the tunnel and reports the status code and latency.

### 6. Config export

An "Export" button downloads a tunnel's configuration as JSON: tunnel info, ingress routing config, and connector info, without any tokens.

## Deployment

This is a single-file Cloudflare Worker. Without GitHub-based auto-deployment, deploy `_worker.js` directly to a Cloudflare Worker.

### Required bindings and variables

| Name | Type | Description |
| --- | --- | --- |
| `TUNNEL_DB` | D1 database binding | Stores alert state, accounts, and activity; a KV binding named `TUNNEL_STATE` also works |
| `CF_ACCOUNT_ID` | Plain variable | Default Cloudflare account ID |
| `CF_API_TOKEN` | Secret | API token for the default account, permissions below |
| `PASSWORD` | Secret | Panel login password, at least 12 characters |
| `SESSION_SECRET` | Secret | Random long string; used for session signing and credential encryption |
| `DEFAULT_SERVICE` | Plain variable, optional | Default local service for new tunnels, e.g. `http://localhost:8001` |

Create the D1 table before first use:

```sql
CREATE TABLE IF NOT EXISTS state (k TEXT PRIMARY KEY, v TEXT NOT NULL);
```

For unattended up/down checks with Telegram alerts, add a Cron trigger to the Worker: `*/5 * * * *`.

### API token permissions

In the current Cloudflare token UI, add two policies:

- Account policy: include only the target account, grant edit on `Cloudflare Tunnel` (summary shows `Cloudflare Tunnel Write`)
- Zone policy: include all zones, grant edit on `DNS` and read on `Zone` (summary shows `DNS Write`, `Zone Read`)

Do not rely on the account-level "DNS Settings / DNS View" permissions; they do not manage DNS records inside a zone, and route changes in the panel will fail.

### Extra hardening

Put the Worker domain behind Cloudflare Access, allowing only your own email via one-time code. Even if the panel password leaks, an attacker still has to pass Access first.

## Files

- `_worker.js`: hardened single-file Worker (backend API + embedded Chinese admin UI)
- `wrangler.toml.example`: Wrangler deployment config example; copy to `wrangler.toml` and fill in your D1 database ID
- `LICENSE`: GPL-3.0 full text (from upstream)
- `README.md`: Chinese documentation
- `README.en.md`: this file
