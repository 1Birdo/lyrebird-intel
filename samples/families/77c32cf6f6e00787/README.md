# Sample family `77c32cf6f6e00787`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `77c32cf6f6e007871b4524ca9afa77950424dda179e69a008ab9224c682fc6ea` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-31 23:18:51 UTC |
| Last seen | 2026-12-31 23:19:18 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`325be98ec67c37c3774c352ddb1753e0cf5e1a2e62db0ff07b0498d9e0f2e38b.zip`](../../325be98ec67c37c3774c352ddb1753e0cf5e1a2e62db0ff07b0498d9e0f2e38b.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `325be98ec67c37c3774c352ddb1753e0cf5e1a2e62db0ff07b0498d9e0f2e38b` | 472 B | — | 2026-12-31 23:18:51 | 2026-12-31 23:19:18 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `325be98ec67c37c3…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
