# Sample family `d1be8081c113e4aa`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d1be8081c113e4aaa8c9fb3b45bce32a74d93dc89c8f6b893dbbcca8e072fdc6` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:26:49 UTC |
| Last seen | 2026-12-26 11:26:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`bfdec15691a292e9dbbe482b0d5287522ed75f79f17bd09c47df1dfb1e4412b5.zip`](../../bfdec15691a292e9dbbe482b0d5287522ed75f79f17bd09c47df1dfb1e4412b5.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `bfdec15691a292e9dbbe482b0d5287522ed75f79f17bd09c47df1dfb1e4412b5` | 338 B | — | 2026-12-26 11:26:49 | 2026-12-26 11:26:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `bfdec15691a292e9…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
