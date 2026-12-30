# Sample family `bcb1fad052decbae`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `bcb1fad052decbaec87d0d1d6555e331a4c3fd87cce42a02bc1e87f2897007b4` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 20:25:56 UTC |
| Last seen | 2026-12-29 20:36:13 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105, T1190 |

## Archive

- [`9037c93465f7b1e446bba94ff27a727bfd40846558a246224ea3f64eb927ef1a.zip`](../../9037c93465f7b1e446bba94ff27a727bfd40846558a246224ea3f64eb927ef1a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `9037c93465f7b1e446bba94ff27a727bfd40846558a246224ea3f64eb927ef1a` | 93 B | — | 2026-12-29 20:25:56 | 2026-12-29 20:36:13 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `9037c93465f7b1e4…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
