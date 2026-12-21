# Sample family `cf518139f4f7ce41`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `cf518139f4f7ce41a427a086ec04bd7f2a2951a3433d233c78fc291fae8b5e89` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | x86, 32-bit, little-endian, static |
| First seen | 2026-12-03 10:37:52 UTC |
| Last seen | 2026-12-07 03:47:59 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`c4283306a7b20aa6a32ba39c8246653aac5f4ff0fb536ec9471c35f277ee8b00.zip`](../../c4283306a7b20aa6a32ba39c8246653aac5f4ff0fb536ec9471c35f277ee8b00.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c4283306a7b20aa6a32ba39c8246653aac5f4ff0fb536ec9471c35f277ee8b00` | 912 B | x86 | 2026-12-03 10:37:52 | 2026-12-07 03:47:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c4283306a7b20aa6…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
