# Sample family `624f7448aabf2297`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `624f7448aabf22977979114035a155936b60602efd7bd8ea6960efd13306a495` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 03:25:49 UTC |
| Last seen | 2026-12-26 03:25:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`9b6ddf88cfaaf52c9ea5d19213c6a210ee377e3d1ab6f0b7ca042a59f2dd9697.zip`](../../9b6ddf88cfaaf52c9ea5d19213c6a210ee377e3d1ab6f0b7ca042a59f2dd9697.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `9b6ddf88cfaaf52c9ea5d19213c6a210ee377e3d1ab6f0b7ca042a59f2dd9697` | 260 B | — | 2026-12-26 03:25:49 | 2026-12-26 03:25:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `9b6ddf88cfaaf52c…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
