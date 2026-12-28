# Sample family `d30ba02f99111ae4`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d30ba02f99111ae47f3cee5ffdc91aceff6020aa9e9ff286079fe3d1cc3f5a4c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 19:45:49 UTC |
| Last seen | 2026-12-15 19:45:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`5bd043545ae8742738386c54ce7b4221441648d7dbfa219a1da15cc065305ca1.zip`](../../5bd043545ae8742738386c54ce7b4221441648d7dbfa219a1da15cc065305ca1.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5bd043545ae8742738386c54ce7b4221441648d7dbfa219a1da15cc065305ca1` | 407 B | — | 2026-12-15 19:45:49 | 2026-12-15 19:45:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5bd043545ae87427…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
