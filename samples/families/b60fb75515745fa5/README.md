# Sample family `b60fb75515745fa5`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `b60fb75515745fa507ac47799c3d924d6b940d3521819ea7d222aa450395af67` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-14 12:26:16 UTC |
| Last seen | 2026-12-14 12:26:16 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`606c2d9019f86d0efd22766fe7cd3c1e3702be5d886283d7514ef4939c7cff4d.zip`](../../606c2d9019f86d0efd22766fe7cd3c1e3702be5d886283d7514ef4939c7cff4d.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `606c2d9019f86d0efd22766fe7cd3c1e3702be5d886283d7514ef4939c7cff4d` | 128 B | — | 2026-12-14 12:26:16 | 2026-12-14 12:26:16 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `606c2d9019f86d0e…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
