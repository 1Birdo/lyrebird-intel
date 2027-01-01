# Sample family `5cb7923c4a92252b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5cb7923c4a92252b8e9b0b94175e47998b071d84108218bd37a2653845fa52cc` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:17:21 UTC |
| Last seen | 2026-12-31 23:17:21 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`96dda388dababf8ccc7b69c403ed1cf087112b0e79939fef008c052bb79a5c6f.zip`](../../96dda388dababf8ccc7b69c403ed1cf087112b0e79939fef008c052bb79a5c6f.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `96dda388dababf8ccc7b69c403ed1cf087112b0e79939fef008c052bb79a5c6f` | 16 B | — | 2026-12-31 23:17:21 | 2026-12-31 23:17:21 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `96dda388dababf8c…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
