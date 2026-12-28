# Sample family `efe55d9e75088bc5`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `efe55d9e75088bc5623d4cf571947dbacb91630aa850213215c89a3615f8879c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 12:38:55 UTC |
| Last seen | 2026-12-16 06:06:48 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`5d9851ce9a1f5ff6a051e6aea003d8324af6e6b28752df5234560f40f920f7a8.zip`](../../5d9851ce9a1f5ff6a051e6aea003d8324af6e6b28752df5234560f40f920f7a8.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5d9851ce9a1f5ff6a051e6aea003d8324af6e6b28752df5234560f40f920f7a8` | 93 B | — | 2026-12-15 12:38:55 | 2026-12-16 06:06:48 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5d9851ce9a1f5ff6…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
