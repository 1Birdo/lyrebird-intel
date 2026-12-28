# Sample family `9a9a09d3fd0aaafb`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `9a9a09d3fd0aaafbe9d7534615b669bb5021d0c340b3b5fb7876ead9acc83c01` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 19:01:11 UTC |
| Last seen | 2026-12-15 19:01:11 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`239ac9b0ba981f07efdcb596b229626b71f62ae09a265500330bd3dd44899e0f.zip`](../../239ac9b0ba981f07efdcb596b229626b71f62ae09a265500330bd3dd44899e0f.zip) -- ZIP, password `infected`.

The archived bytes named this sensor's own address or hostname; each occurrence was rewritten to `[sensor]` and the entry is named `<sha256>.redacted.bin`. Its own digest is in the table below. Everything else is byte-for-byte as captured.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `239ac9b0ba981f07efdcb596b229626b71f62ae09a265500330bd3dd44899e0f` | 728 B | — | 2026-12-15 19:01:11 | 2026-12-15 19:01:11 | redacted (`745479fa84f0e643…`) | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `239ac9b0ba981f07…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
