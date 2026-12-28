# Sample family `c11748c4a7293cfd`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c11748c4a7293cfd35bc6f1bf031671d1111b0750da7492c8fe6b5c520a7758d` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | sparc, 32-bit, big-endian |
| First seen | 2026-12-22 09:09:03 UTC |
| Last seen | 2026-12-25 12:01:22 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`23aabfcd9499c384366f5e88311125ed4894b6c7db237956773d5d5631a04ebe.zip`](../../23aabfcd9499c384366f5e88311125ed4894b6c7db237956773d5d5631a04ebe.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `23aabfcd9499c384366f5e88311125ed4894b6c7db237956773d5d5631a04ebe` | 64 B | sparc | 2026-12-22 09:09:03 | 2026-12-25 12:01:22 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `23aabfcd9499c384…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
