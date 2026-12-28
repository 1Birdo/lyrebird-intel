# Sample family `fee9ad8e79adfca4`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `fee9ad8e79adfca4ef531f10b11a1c541ff18bd921af220b2269988400f95178` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 05:47:06 UTC |
| Last seen | 2026-12-16 05:47:06 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`ab314e835d4a33272351bab25793ea3983437dab42348823da7568db7c3ce3ec.zip`](../../ab314e835d4a33272351bab25793ea3983437dab42348823da7568db7c3ce3ec.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ab314e835d4a33272351bab25793ea3983437dab42348823da7568db7c3ce3ec` | 57 B | — | 2026-12-16 05:47:06 | 2026-12-16 05:47:06 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ab314e835d4a3327…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
