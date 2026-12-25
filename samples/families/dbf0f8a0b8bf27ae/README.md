# Sample family `dbf0f8a0b8bf27ae`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `dbf0f8a0b8bf27ae1029c0bf7285e3c0f40cb017a7d9cec97545bf167cd0fe1d` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | ppc, 32-bit, big-endian |
| First seen | 2026-12-25 10:05:20 UTC |
| Last seen | 2026-12-25 11:35:27 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`6b3de3c6598cfe89a92184380f4cfcd789c33459932b372658d94e3ee37ef6d4.zip`](../../6b3de3c6598cfe89a92184380f4cfcd789c33459932b372658d94e3ee37ef6d4.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `6b3de3c6598cfe89a92184380f4cfcd789c33459932b372658d94e3ee37ef6d4` | 64 B | ppc | 2026-12-25 10:05:20 | 2026-12-25 11:35:27 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `6b3de3c6598cfe89…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
