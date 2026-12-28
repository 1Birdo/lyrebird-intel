# Sample family `81fad34960b5200e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `81fad34960b5200ecbd05567569d7ca226a4e253529fb6b06a61474cf8f11f62` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:23:22 UTC |
| Last seen | 2026-12-26 11:23:22 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`c59922f107189d501e1efb5578dedf0d1cbd5538a6f4a50a4bb986327fb5e94f.zip`](../../c59922f107189d501e1efb5578dedf0d1cbd5538a6f4a50a4bb986327fb5e94f.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c59922f107189d501e1efb5578dedf0d1cbd5538a6f4a50a4bb986327fb5e94f` | 329 B | — | 2026-12-26 11:23:22 | 2026-12-26 11:23:22 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c59922f107189d50…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
