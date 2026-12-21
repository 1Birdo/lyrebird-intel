# Sample family `408a582153236514`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `408a582153236514b1fb255ccbe19c0570cd22fd5331b5fa8969a2b237f4abf7` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 01:17:49 UTC |
| Last seen | 2026-12-13 01:17:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`e323be79602a7bffe34aaef1b2ab024a82029dca131d58698b9f8beb3834cf1e.zip`](../../e323be79602a7bffe34aaef1b2ab024a82029dca131d58698b9f8beb3834cf1e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `e323be79602a7bffe34aaef1b2ab024a82029dca131d58698b9f8beb3834cf1e` | 100 B | — | 2026-12-13 01:17:49 | 2026-12-13 01:17:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `e323be79602a7bff…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
