# Sample family `fe854a4ab083e1c3`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `fe854a4ab083e1c3ed230653986da649bb822aa69a8f0e0003447024b0a779e9` |
| Members | 2 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 09:36:13 UTC |
| Last seen | 2026-12-29 09:39:08 UTC |
| Delivering addresses | 2 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`0d27a836a92c0503b3abd7a0a885c2ae89b27caae99c0b23d68ee8cadb7734a0.zip`](../../0d27a836a92c0503b3abd7a0a885c2ae89b27caae99c0b23d68ee8cadb7734a0.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1547ff5ebc3d605543d3ec416a1e0890cce53c13e948ec79b59e8c870f7cb821` | 92 B | — | 2026-12-29 09:36:13 | 2026-12-29 09:36:13 | variant of `0d27a836a92c0503…` | — |
| `0d27a836a92c0503b3abd7a0a885c2ae89b27caae99c0b23d68ee8cadb7734a0` | 95 B | — | 2026-12-29 09:39:08 | 2026-12-29 09:39:08 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1547ff5ebc3d6055…` redis SET over redis
- `0d27a836a92c0503…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
