# Sample family `cef37224d43660f6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `cef37224d43660f630a2083d69311019a2cf8f3f40658110a29076a72a2b9bbf` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 04:03:43 UTC |
| Last seen | 2026-12-31 05:01:26 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`7826ece098bd4df81208e3b951d8a2a0e1c81111d5df2b4722da06083ca9eba9.zip`](../../7826ece098bd4df81208e3b951d8a2a0e1c81111d5df2b4722da06083ca9eba9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `7826ece098bd4df81208e3b951d8a2a0e1c81111d5df2b4722da06083ca9eba9` | 175 B | — | 2026-12-31 04:03:43 | 2026-12-31 05:01:26 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `7826ece098bd4df8…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
