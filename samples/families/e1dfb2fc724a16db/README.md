# Sample family `e1dfb2fc724a16db`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `e1dfb2fc724a16db714c2455b61dd5356f5d8858aafa4ecca79218d7a56e97c0` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-09 22:06:42 UTC |
| Last seen | 2026-12-09 22:06:42 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`a4be482baf718d602dae6c39c7a558fc9ce48ca2278bc9000d2311183965fbd7.zip`](../../a4be482baf718d602dae6c39c7a558fc9ce48ca2278bc9000d2311183965fbd7.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a4be482baf718d602dae6c39c7a558fc9ce48ca2278bc9000d2311183965fbd7` | 1,005 B | — | 2026-12-09 22:06:42 | 2026-12-09 22:06:42 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a4be482baf718d60…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
