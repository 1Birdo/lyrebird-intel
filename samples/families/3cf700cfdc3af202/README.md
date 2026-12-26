# Sample family `3cf700cfdc3af202`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `3cf700cfdc3af20245abace1c5ad9de3c2b5da101cf54effac048ff55aab967b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-12 19:27:50 UTC |
| Last seen | 2026-12-26 11:23:20 UTC |
| Delivering addresses | 3 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`486d9affb60dbb0063b03d8e23a6ccf6364ce203dc3a9f56f20e750eb41ecade.zip`](../../486d9affb60dbb0063b03d8e23a6ccf6364ce203dc3a9f56f20e750eb41ecade.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `486d9affb60dbb0063b03d8e23a6ccf6364ce203dc3a9f56f20e750eb41ecade` | 8 B | — | 2026-12-12 19:27:50 | 2026-12-26 11:23:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `486d9affb60dbb00…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
