# Sample family `de5656842a7634b7`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `de5656842a7634b7062e295848546673ffe73e861adde7b5026ce0d9328251cc` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-24 23:42:42 UTC |
| Last seen | 2026-12-24 23:42:42 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`da622de2e93e97e6a4f72b0f0dc12f33ae71ff1c4bcfbae2885a802e381a799b.zip`](../../da622de2e93e97e6a4f72b0f0dc12f33ae71ff1c4bcfbae2885a802e381a799b.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `da622de2e93e97e6a4f72b0f0dc12f33ae71ff1c4bcfbae2885a802e381a799b` | 79 B | — | 2026-12-24 23:42:42 | 2026-12-24 23:42:42 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `da622de2e93e97e6…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
