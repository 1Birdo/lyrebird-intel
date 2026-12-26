# Sample family `d15c5ab371fcdd18`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d15c5ab371fcdd18a330c9d6a89d1e5912bc428f54a7ff0902a0eef6f12ed404` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 03:25:49 UTC |
| Last seen | 2026-12-26 03:25:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`031443f0c0d7c9aaf10b55ca2efdeb5b6d3790d6985bc0a3e23cb95c564df6a9.zip`](../../031443f0c0d7c9aaf10b55ca2efdeb5b6d3790d6985bc0a3e23cb95c564df6a9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `031443f0c0d7c9aaf10b55ca2efdeb5b6d3790d6985bc0a3e23cb95c564df6a9` | 48 B | — | 2026-12-26 03:25:49 | 2026-12-26 03:25:49 | published | unknown to VirusTotal |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `031443f0c0d7c9aa…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
