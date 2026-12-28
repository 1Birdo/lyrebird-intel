# Sample family `69b755b998d2c745`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `69b755b998d2c745ac8051b339d12742b67f24b600612a0098f6d1c4537ec454` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 07:29:13 UTC |
| Last seen | 2026-12-16 07:29:13 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`4d11786cb24f8d822dc3ba4746547d0065fc7a04d206870f5fa223fbf5d083f9.zip`](../../4d11786cb24f8d822dc3ba4746547d0065fc7a04d206870f5fa223fbf5d083f9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `4d11786cb24f8d822dc3ba4746547d0065fc7a04d206870f5fa223fbf5d083f9` | 14 B | — | 2026-12-16 07:29:13 | 2026-12-16 07:29:13 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `4d11786cb24f8d82…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
