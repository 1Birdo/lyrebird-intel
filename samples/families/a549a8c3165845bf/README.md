# Sample family `a549a8c3165845bf`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a549a8c3165845bf7bec6187ad95320fea4ce28ef7c91d162200e7d2b6897c6e` |
| Members | 2 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 22:38:54 UTC |
| Last seen | 2026-12-15 23:21:39 UTC |
| Delivering addresses | 2 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`1d7f7e4718519e3741469be7814207d4d4d898da883be4548c0073ed8419483e.zip`](../../1d7f7e4718519e3741469be7814207d4d4d898da883be4548c0073ed8419483e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1d7f7e4718519e3741469be7814207d4d4d898da883be4548c0073ed8419483e` | 94 B | — | 2026-12-15 22:38:54 | 2026-12-15 22:38:54 | published | — |
| `c2c457ecd76d7b1fe03d52d0aa86706dd5ae6f73577712d4d2005d1b0446b585` | 94 B | — | 2026-12-15 23:12:05 | 2026-12-15 23:21:39 | variant of `1d7f7e4718519e37…` | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1d7f7e4718519e37…` redis SET over redis
- `c2c457ecd76d7b1f…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
