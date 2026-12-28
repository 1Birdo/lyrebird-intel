# Sample family `ad674ef5f5cfa1dd`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ad674ef5f5cfa1dd9e1d5683f9b78cf3cac017b629be97f7da8f7a615dc068e1` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-14 11:27:22 UTC |
| Last seen | 2026-12-14 11:27:22 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`a5465edd7d25ec455cfc82ce90cd3970420e4b4e273e516b7baf98110043489e.zip`](../../a5465edd7d25ec455cfc82ce90cd3970420e4b4e273e516b7baf98110043489e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a5465edd7d25ec455cfc82ce90cd3970420e4b4e273e516b7baf98110043489e` | 98 B | — | 2026-12-14 11:27:22 | 2026-12-14 11:27:22 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a5465edd7d25ec45…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
