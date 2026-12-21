# Sample family `228d400c71c67cb1`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `228d400c71c67cb127e457c6a4bdf09988dacd6c2d6d25c8c12c864e18e28c0c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 19:01:10 UTC |
| Last seen | 2026-12-15 19:01:10 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`f8884012f825f6562771dff3899687d759eae8937167729ce8a124c65de1be17.zip`](../../f8884012f825f6562771dff3899687d759eae8937167729ce8a124c65de1be17.zip) -- ZIP, password `infected`.

The archived bytes named this sensor's own address or hostname; each occurrence was rewritten to `[sensor]` and the entry is named `<sha256>.redacted.bin`. Its own digest is in the table below. Everything else is byte-for-byte as captured.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `f8884012f825f6562771dff3899687d759eae8937167729ce8a124c65de1be17` | 718 B | — | 2026-12-15 19:01:10 | 2026-12-15 19:01:10 | redacted (`2091c26f574b0047…`) | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `f8884012f825f656…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
