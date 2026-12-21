# Sample family `002becb9356c7c91`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `002becb9356c7c9158364debd21c84caf599b5ec6c97c88a0e771a54fe974b0c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-08 08:10:27 UTC |
| Last seen | 2026-12-08 08:10:27 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`58d4e4437a2b1c908996e0c48cfcaf4f85932891238b53e214dcf68551182e7c.zip`](../../58d4e4437a2b1c908996e0c48cfcaf4f85932891238b53e214dcf68551182e7c.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `58d4e4437a2b1c908996e0c48cfcaf4f85932891238b53e214dcf68551182e7c` | 164 B | — | 2026-12-08 08:10:27 | 2026-12-08 08:10:27 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `58d4e4437a2b1c90…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
