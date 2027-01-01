# Sample family `bcd6b13cd5487717`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `bcd6b13cd54877170b0a5c8614749206d64d1c853ac1022d82bb0444e000cd7e` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:40 UTC |
| Last seen | 2026-12-31 23:19:40 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`a19ff156b664e6d21a249087daca0321f7edecb81ed041df7486d70b0d1510b9.zip`](../../a19ff156b664e6d21a249087daca0321f7edecb81ed041df7486d70b0d1510b9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a19ff156b664e6d21a249087daca0321f7edecb81ed041df7486d70b0d1510b9` | 3,473 B | — | 2026-12-31 23:19:40 | 2026-12-31 23:19:40 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a19ff156b664e6d2…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
