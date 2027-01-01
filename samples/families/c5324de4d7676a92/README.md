# Sample family `c5324de4d7676a92`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c5324de4d7676a9259a49fc5c831c63fbc8020ff283bc6b036eac346df5fd127` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:39 UTC |
| Last seen | 2026-12-31 23:19:39 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`64e508b49349678ba882bd5a5a62ddd43348cd13345d7331311ed47e72c09d60.zip`](../../64e508b49349678ba882bd5a5a62ddd43348cd13345d7331311ed47e72c09d60.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `64e508b49349678ba882bd5a5a62ddd43348cd13345d7331311ed47e72c09d60` | 837 B | — | 2026-12-31 23:19:39 | 2026-12-31 23:19:39 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `64e508b49349678b…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
