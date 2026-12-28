# Sample family `f386a35331fe9cb1`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `f386a35331fe9cb1b71a2d36eca1d1306f3acaaeca56a98b148b026eea0f05e7` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:23:31 UTC |
| Last seen | 2026-12-26 11:23:31 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`c973ffe5f4418eb4d477355dddee85cf0090c06e1d9aabe13d389c61c78a19e1.zip`](../../c973ffe5f4418eb4d477355dddee85cf0090c06e1d9aabe13d389c61c78a19e1.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c973ffe5f4418eb4d477355dddee85cf0090c06e1d9aabe13d389c61c78a19e1` | 3,768 B | — | 2026-12-26 11:23:31 | 2026-12-26 11:23:31 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c973ffe5f4418eb4…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
