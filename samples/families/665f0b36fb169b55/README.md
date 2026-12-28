# Sample family `665f0b36fb169b55`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `665f0b36fb169b55b81ee05460ece2a75d5bb505870a6f0d29a78debc31992aa` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 06:34:27 UTC |
| Last seen | 2026-12-16 06:34:27 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`fba75a1723dbae8624e1ca613dd89a6aaa1e348417aa1259ca73f5e9f59992fc.zip`](../../fba75a1723dbae8624e1ca613dd89a6aaa1e348417aa1259ca73f5e9f59992fc.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `fba75a1723dbae8624e1ca613dd89a6aaa1e348417aa1259ca73f5e9f59992fc` | 195 B | — | 2026-12-16 06:34:27 | 2026-12-16 06:34:27 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `fba75a1723dbae86…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
