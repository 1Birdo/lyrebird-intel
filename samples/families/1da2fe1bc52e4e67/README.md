# Sample family `1da2fe1bc52e4e67`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `1da2fe1bc52e4e67ebb9332c5893d11558aa4a1f2d69a2fccf2f1b0de212dd55` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | mips, 32-bit, little-endian |
| First seen | 2026-12-03 10:36:45 UTC |
| Last seen | 2026-12-22 09:03:59 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`6586d8f06a628474496487dc337b3babe54b6209275cc390a9d3b46921a53210.zip`](../../6586d8f06a628474496487dc337b3babe54b6209275cc390a9d3b46921a53210.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `6586d8f06a628474496487dc337b3babe54b6209275cc390a9d3b46921a53210` | 64 B | mips | 2026-12-03 10:36:45 | 2026-12-22 09:03:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `6586d8f06a628474…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
