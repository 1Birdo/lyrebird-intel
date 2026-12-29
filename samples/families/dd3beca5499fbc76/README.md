# Sample family `dd3beca5499fbc76`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `dd3beca5499fbc76044652d8105913d6510cd176470387586d55f597b8381d4b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 11:48:00 UTC |
| Last seen | 2026-12-29 11:48:00 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`d739b0fb236177fcc62de85bf2f093c5dce03882608cf949f0d3dd1de56043cf.zip`](../../d739b0fb236177fcc62de85bf2f093c5dce03882608cf949f0d3dd1de56043cf.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d739b0fb236177fcc62de85bf2f093c5dce03882608cf949f0d3dd1de56043cf` | 73 B | — | 2026-12-29 11:48:00 | 2026-12-29 11:48:00 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d739b0fb236177fc…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
