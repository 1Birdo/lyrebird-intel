# Sample family `6dd2057f7b9942fc`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `6dd2057f7b9942fc5c984da4e0518c35a0da43982a90a983cb859afae10594a0` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 11:47:52 UTC |
| Last seen | 2026-12-29 11:47:52 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`ed05df39fb10e6e88552006616b61e26985e7f19d03c186a4c5ee63826eb54c9.zip`](../../ed05df39fb10e6e88552006616b61e26985e7f19d03c186a4c5ee63826eb54c9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ed05df39fb10e6e88552006616b61e26985e7f19d03c186a4c5ee63826eb54c9` | 191 B | — | 2026-12-29 11:47:52 | 2026-12-29 11:47:52 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ed05df39fb10e6e8…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
