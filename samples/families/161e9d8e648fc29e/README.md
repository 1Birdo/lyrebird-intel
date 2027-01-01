# Sample family `161e9d8e648fc29e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `161e9d8e648fc29e68868641519dc5567a92a0ff5c8da990eb505de21028c121` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:37 UTC |
| Last seen | 2026-12-31 23:19:37 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`bfa7bac052f17848303871061396a3b9b4f0593ace9cbc5fcd8a61702d9cc32b.zip`](../../bfa7bac052f17848303871061396a3b9b4f0593ace9cbc5fcd8a61702d9cc32b.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `bfa7bac052f17848303871061396a3b9b4f0593ace9cbc5fcd8a61702d9cc32b` | 834 B | — | 2026-12-31 23:19:37 | 2026-12-31 23:19:37 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `bfa7bac052f17848…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
