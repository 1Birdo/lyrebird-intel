# Sample family `5057d6151a1aaea6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5057d6151a1aaea67e0d69bd4b1629140581d13892cba83e3d7ad1836d3afc17` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-30 08:27:42 UTC |
| Last seen | 2026-12-30 08:27:42 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`cb0edc1846dd3710d1a26ba36fa1a0fea3a7e80f6aca5a7d4987014c140971f0.zip`](../../cb0edc1846dd3710d1a26ba36fa1a0fea3a7e80f6aca5a7d4987014c140971f0.zip) -- ZIP, password `infected`.

The archived bytes named this sensor's own address or hostname; each occurrence was rewritten to `[sensor]` and the entry is named `<sha256>.redacted.bin`. Its own digest is in the table below. Everything else is byte-for-byte as captured.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `cb0edc1846dd3710d1a26ba36fa1a0fea3a7e80f6aca5a7d4987014c140971f0` | 100 B | — | 2026-12-30 08:27:42 | 2026-12-30 08:27:42 | redacted (`9a4395d10a189cbb…`) | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `cb0edc1846dd3710…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
