# Sample family `735aefc018c97da4`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `735aefc018c97da40404759e0080e3367e916e2c16f47a454a199ded3c0e6e62` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 17:20:26 UTC |
| Last seen | 2026-12-15 17:32:31 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`df0a88248a994c7975a3b8f7a9810dbcfc68cf3531ad24b87c9a11660a502571.zip`](../../df0a88248a994c7975a3b8f7a9810dbcfc68cf3531ad24b87c9a11660a502571.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `df0a88248a994c7975a3b8f7a9810dbcfc68cf3531ad24b87c9a11660a502571` | 179 B | — | 2026-12-15 17:20:26 | 2026-12-15 17:32:31 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `df0a88248a994c79…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
