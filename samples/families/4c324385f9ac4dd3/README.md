# Sample family `4c324385f9ac4dd3`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `4c324385f9ac4dd3974b6f303b380140f7c1865fa349e3cd016f86e2a22e6045` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-30 04:56:48 UTC |
| Last seen | 2026-12-30 04:56:48 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`110c1df2e64227c0f64bc78ca21516e9c44db56b574f43b16916cda6658b2d59.zip`](../../110c1df2e64227c0f64bc78ca21516e9c44db56b574f43b16916cda6658b2d59.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `110c1df2e64227c0f64bc78ca21516e9c44db56b574f43b16916cda6658b2d59` | 1,018 B | — | 2026-12-30 04:56:48 | 2026-12-30 04:56:48 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `110c1df2e64227c0…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
