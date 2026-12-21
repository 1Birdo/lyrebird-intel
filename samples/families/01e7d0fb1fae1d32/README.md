# Sample family `01e7d0fb1fae1d32`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `01e7d0fb1fae1d32e6abfa2f27d042c211d9b0bbba5f0f96dccd5657885c798e` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 07:29:13 UTC |
| Last seen | 2026-12-16 07:29:13 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`fe4b4a687c7dbbeb1ff9e762f4ba2cf1b13c61ca2677523e75fb37ead320f714.zip`](../../fe4b4a687c7dbbeb1ff9e762f4ba2cf1b13c61ca2677523e75fb37ead320f714.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `fe4b4a687c7dbbeb1ff9e762f4ba2cf1b13c61ca2677523e75fb37ead320f714` | 210 B | — | 2026-12-16 07:29:13 | 2026-12-16 07:29:13 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `fe4b4a687c7dbbeb…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
