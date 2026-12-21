# Sample family `bfad84e4bf4151b6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `bfad84e4bf4151b6cf36a6d514a7ecd989a27959161ae75fd2dc552bddb0f0cc` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | x86, 32-bit, little-endian |
| First seen | 2026-12-03 10:37:51 UTC |
| Last seen | 2026-12-07 03:47:58 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`a491bde0b5aff9ae04e18eee968bca3aa21fba1a438d1b1635f27d33f7340b6d.zip`](../../a491bde0b5aff9ae04e18eee968bca3aa21fba1a438d1b1635f27d33f7340b6d.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a491bde0b5aff9ae04e18eee968bca3aa21fba1a438d1b1635f27d33f7340b6d` | 64 B | x86 | 2026-12-03 10:37:51 | 2026-12-07 03:47:58 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a491bde0b5aff9ae…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
