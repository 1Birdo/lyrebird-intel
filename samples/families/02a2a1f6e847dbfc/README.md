# Sample family `02a2a1f6e847dbfc`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `02a2a1f6e847dbfc980dbebed104dedb1a68a80ccef457755f1a98526d163c0a` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | mips, 32-bit, big-endian, static |
| First seen | 2026-11-17 09:40:55 UTC |
| Last seen | 2026-12-22 09:04:32 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`243e2c9fad71045dd0bcc48493fe019f5ac2d07fdde8b38e6706aaa2a229d4b2.zip`](../../243e2c9fad71045dd0bcc48493fe019f5ac2d07fdde8b38e6706aaa2a229d4b2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `243e2c9fad71045dd0bcc48493fe019f5ac2d07fdde8b38e6706aaa2a229d4b2` | 1,584 B | mips | 2026-11-17 09:40:55 | 2026-12-22 09:04:32 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `243e2c9fad71045d…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
