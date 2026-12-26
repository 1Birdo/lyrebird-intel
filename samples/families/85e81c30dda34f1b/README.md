# Sample family `85e81c30dda34f1b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `85e81c30dda34f1bd341e087d68fe89f4f3040b047c25e56154c9520f285b601` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:23:21 UTC |
| Last seen | 2026-12-26 11:23:21 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`897e9df996c43ddbb6bac9df97cae47f707a532a24a0b916f814feade9d31548.zip`](../../897e9df996c43ddbb6bac9df97cae47f707a532a24a0b916f814feade9d31548.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `897e9df996c43ddbb6bac9df97cae47f707a532a24a0b916f814feade9d31548` | 56 B | — | 2026-12-26 11:23:21 | 2026-12-26 11:23:21 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `897e9df996c43ddb…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
