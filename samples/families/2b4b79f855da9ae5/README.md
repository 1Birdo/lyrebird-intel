# Sample family `2b4b79f855da9ae5`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `2b4b79f855da9ae5a11150bd1bd0bf28c2f499ff31989aaa6ca297b25f16136b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-12 18:51:28 UTC |
| Last seen | 2026-12-12 18:53:05 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`a9cb4cdd450ec23fd5c230914c333b0ecdc2ae2bfadefc58109d1ebbe2618efc.zip`](../../a9cb4cdd450ec23fd5c230914c333b0ecdc2ae2bfadefc58109d1ebbe2618efc.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a9cb4cdd450ec23fd5c230914c333b0ecdc2ae2bfadefc58109d1ebbe2618efc` | 197 B | — | 2026-12-12 18:51:28 | 2026-12-12 18:53:05 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a9cb4cdd450ec23f…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
