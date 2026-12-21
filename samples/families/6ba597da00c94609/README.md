# Sample family `6ba597da00c94609`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `6ba597da00c94609bff3a83b6d74409810d4fa7016969704d9a810d926ba15fd` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 07:51:55 UTC |
| Last seen | 2026-12-16 07:51:55 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`1b8fc3253a0fab0ee07c926c5108776f93d7fe0e697688683c5c41d5d4258c01.zip`](../../1b8fc3253a0fab0ee07c926c5108776f93d7fe0e697688683c5c41d5d4258c01.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1b8fc3253a0fab0ee07c926c5108776f93d7fe0e697688683c5c41d5d4258c01` | 160 B | — | 2026-12-16 07:51:55 | 2026-12-16 07:51:55 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1b8fc3253a0fab0e…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
