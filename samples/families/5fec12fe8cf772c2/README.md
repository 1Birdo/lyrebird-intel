# Sample family `5fec12fe8cf772c2`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5fec12fe8cf772c203c27da36230a97a827afe019cbe81f53e29b8b0fcf9edef` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 03:25:48 UTC |
| Last seen | 2026-12-26 03:25:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`5ca587dd3263f0f00987eef00603015e8e8f53f94f7e253f55538dda921d53e1.zip`](../../5ca587dd3263f0f00987eef00603015e8e8f53f94f7e253f55538dda921d53e1.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5ca587dd3263f0f00987eef00603015e8e8f53f94f7e253f55538dda921d53e1` | 255 B | — | 2026-12-26 03:25:48 | 2026-12-26 03:25:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5ca587dd3263f0f0…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
