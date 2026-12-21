# Sample family `cbcfb117ca3ab504`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `cbcfb117ca3ab504d992d00a157d2e8c1c87132511845a930f3ae1ff0c19ea3b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 19:41:00 UTC |
| Last seen | 2026-12-15 19:41:00 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`da92de894423a8b380df77de166fba7fcb6714eb0ed588fcbb983488b549b50e.zip`](../../da92de894423a8b380df77de166fba7fcb6714eb0ed588fcbb983488b549b50e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `da92de894423a8b380df77de166fba7fcb6714eb0ed588fcbb983488b549b50e` | 92 B | — | 2026-12-15 19:41:00 | 2026-12-15 19:41:00 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `da92de894423a8b3…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
