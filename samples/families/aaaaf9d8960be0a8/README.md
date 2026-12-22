# Sample family `aaaaf9d8960be0a8`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `aaaaf9d8960be0a8d7f30a11f31816c9f8debd1347d3f4039c66767e1b0868a4` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | mips, 32-bit, little-endian, static |
| First seen | 2026-12-03 10:36:47 UTC |
| Last seen | 2026-12-22 09:04:01 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`867d2a032befc38edd8f38a67635011c586d4a21eacf29fe0ce9bc17edbee028.zip`](../../867d2a032befc38edd8f38a67635011c586d4a21eacf29fe0ce9bc17edbee028.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `867d2a032befc38edd8f38a67635011c586d4a21eacf29fe0ce9bc17edbee028` | 1,632 B | mips | 2026-12-03 10:36:47 | 2026-12-22 09:04:01 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `867d2a032befc38e…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
