# Sample family `e9003a5818c3fcd2`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `e9003a5818c3fcd232a7f39ac44f8f10ac1938513ccb8d9f36444ed2dd677a65` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-06 00:46:17 UTC |
| Last seen | 2026-12-06 00:46:17 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`b6a9bc8049b53e73d5e08839fa6d6eec0fbe49840a3d8527570f896b0ebe9f69.zip`](../../b6a9bc8049b53e73d5e08839fa6d6eec0fbe49840a3d8527570f896b0ebe9f69.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b6a9bc8049b53e73d5e08839fa6d6eec0fbe49840a3d8527570f896b0ebe9f69` | 114 B | — | 2026-12-06 00:46:17 | 2026-12-06 00:46:17 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b6a9bc8049b53e73…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
