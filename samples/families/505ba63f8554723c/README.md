# Sample family `505ba63f8554723c`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `505ba63f8554723cd9f9fd0cb9d516a9f4ffb6a235f6b010c76448d7b1d61a0b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 18:54:17 UTC |
| Last seen | 2026-12-15 18:54:17 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`bc73576322b1d4f58abd2103b814b6c3235f060344df21100fbe95ee80b0f4f2.zip`](../../bc73576322b1d4f58abd2103b814b6c3235f060344df21100fbe95ee80b0f4f2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `bc73576322b1d4f58abd2103b814b6c3235f060344df21100fbe95ee80b0f4f2` | 936 B | — | 2026-12-15 18:54:17 | 2026-12-15 18:54:17 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `bc73576322b1d4f5…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
