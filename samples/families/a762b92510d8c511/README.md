# Sample family `a762b92510d8c511`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a762b92510d8c5118a15cc22b62a24c50f7f5afe54ca2a47f08e6fc49601f850` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 02:29:25 UTC |
| Last seen | 2026-12-29 02:29:25 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`da46b41d32aefd09940c832e49303df90f9cc0fc04ab834625494f6758327d79.zip`](../../da46b41d32aefd09940c832e49303df90f9cc0fc04ab834625494f6758327d79.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `da46b41d32aefd09940c832e49303df90f9cc0fc04ab834625494f6758327d79` | 349 B | — | 2026-12-29 02:29:25 | 2026-12-29 02:29:25 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `da46b41d32aefd09…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
