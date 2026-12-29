# Sample family `f9cd87eca30634c6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `f9cd87eca30634c693bb54bfc8b9771a908642a885530469e45520475bcf5009` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 11:48:08 UTC |
| Last seen | 2026-12-29 11:48:08 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`78b27b06db0a06bf3a15185b9985b2d685d21fcc533fe4b9190f542800674d43.zip`](../../78b27b06db0a06bf3a15185b9985b2d685d21fcc533fe4b9190f542800674d43.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `78b27b06db0a06bf3a15185b9985b2d685d21fcc533fe4b9190f542800674d43` | 33 B | — | 2026-12-29 11:48:08 | 2026-12-29 11:48:08 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `78b27b06db0a06bf…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
