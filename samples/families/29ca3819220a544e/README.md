# Sample family `29ca3819220a544e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `29ca3819220a544eed6c16d85aaf5aa61bf039241e9200329ff07495bc93017d` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-27 19:13:35 UTC |
| Last seen | 2026-12-29 02:04:12 UTC |
| Delivering addresses | 2 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1190 |

## Archive

- [`7c28319972e9aa06539ad5ace29949b37deda8a0168f3f3ea8c9af8f30679bd4.zip`](../../7c28319972e9aa06539ad5ace29949b37deda8a0168f3f3ea8c9af8f30679bd4.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `7c28319972e9aa06539ad5ace29949b37deda8a0168f3f3ea8c9af8f30679bd4` | 730 B | — | 2026-12-27 19:13:35 | 2026-12-29 02:04:12 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `7c28319972e9aa06…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
