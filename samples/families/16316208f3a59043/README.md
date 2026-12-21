# Sample family `16316208f3a59043`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `16316208f3a590435d3301bd797354936eb155c5ac89e9a2ecd4b2ba45d2900c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-08 08:10:27 UTC |
| Last seen | 2026-12-08 08:10:27 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`b53253f81ba4500df560b99a65e9fb1b081f14bb311705b029264c07b2675a50.zip`](../../b53253f81ba4500df560b99a65e9fb1b081f14bb311705b029264c07b2675a50.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b53253f81ba4500df560b99a65e9fb1b081f14bb311705b029264c07b2675a50` | 196 B | — | 2026-12-08 08:10:27 | 2026-12-08 08:10:27 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b53253f81ba4500d…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
