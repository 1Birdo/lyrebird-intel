# Sample family `e58d6d7c2c67ba0e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `e58d6d7c2c67ba0ee300ca4775069289e819a510c32d0c58aea5e41fc9ecdb24` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | mips, 32-bit, big-endian |
| First seen | 2026-11-17 09:40:53 UTC |
| Last seen | 2026-12-22 09:04:30 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`285b35caf0c53463cea0ab7d26864515554274e1288651de37bcc00c0e19e4f6.zip`](../../285b35caf0c53463cea0ab7d26864515554274e1288651de37bcc00c0e19e4f6.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `285b35caf0c53463cea0ab7d26864515554274e1288651de37bcc00c0e19e4f6` | 64 B | mips | 2026-11-17 09:40:53 | 2026-12-22 09:04:30 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `285b35caf0c53463…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
