# Sample family `cb88722f301f3d89`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `cb88722f301f3d89be3ec17a32eda7d201b73cf311f7fb3c008d3754d29b2c21` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 18:57:05 UTC |
| Last seen | 2026-12-15 18:57:05 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`943b3745282a3b4b84e646030bf1108e1c03f20e528cc58d683e4eb0e515eaf3.zip`](../../943b3745282a3b4b84e646030bf1108e1c03f20e528cc58d683e4eb0e515eaf3.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `943b3745282a3b4b84e646030bf1108e1c03f20e528cc58d683e4eb0e515eaf3` | 706 B | — | 2026-12-15 18:57:05 | 2026-12-15 18:57:05 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `943b3745282a3b4b…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
