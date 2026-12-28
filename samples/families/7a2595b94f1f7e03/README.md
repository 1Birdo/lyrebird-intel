# Sample family `7a2595b94f1f7e03`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `7a2595b94f1f7e03787fb156c825d9764516e1a1849be39ccbe73771bf3b0b23` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:23:48 UTC |
| Last seen | 2026-12-26 11:23:48 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`22eee88823b349d87a75272478d7706aff4312ff9fe6cf8fad43cbf6c5f348e2.zip`](../../22eee88823b349d87a75272478d7706aff4312ff9fe6cf8fad43cbf6c5f348e2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `22eee88823b349d87a75272478d7706aff4312ff9fe6cf8fad43cbf6c5f348e2` | 3,758 B | — | 2026-12-26 11:23:48 | 2026-12-26 11:23:48 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `22eee88823b349d8…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
