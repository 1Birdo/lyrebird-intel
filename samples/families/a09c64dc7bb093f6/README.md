# Sample family `a09c64dc7bb093f6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a09c64dc7bb093f6873789ea4896e44252fd40b8e1dcac0e69c2c71eaa7671bf` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 17:12:44 UTC |
| Last seen | 2026-12-15 17:12:44 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`b876934af3a989d1c20c5512a05b95b8f19dcc6b0e7540a3be59fbd1c16f87b9.zip`](../../b876934af3a989d1c20c5512a05b95b8f19dcc6b0e7540a3be59fbd1c16f87b9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b876934af3a989d1c20c5512a05b95b8f19dcc6b0e7540a3be59fbd1c16f87b9` | 79 B | — | 2026-12-15 17:12:44 | 2026-12-15 17:12:44 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b876934af3a989d1…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
