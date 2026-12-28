# Sample family `a2dd65d277188638`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a2dd65d2771886382d92236cd9d79758d926a062cc9182f8e97b074ecd7df665` |
| Members | 2 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | arm, 32-bit, little-endian |
| First seen | 2026-11-17 09:36:03 UTC |
| Last seen | 2026-12-26 04:11:22 UTC |
| Delivering addresses | 2 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`981c28fcd7d23759770eb64c177d48ee5dc43967478a998402f338138bb5e60c.zip`](../../981c28fcd7d23759770eb64c177d48ee5dc43967478a998402f338138bb5e60c.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c72a8a6ba6a772226b10cd95ac34a4bf0eb39db1742eff66a9c273ced8fd4754` | 64 B | arm | 2026-11-17 09:36:03 | 2026-12-25 11:48:06 | variant of `981c28fcd7d23759…` | — |
| `981c28fcd7d23759770eb64c177d48ee5dc43967478a998402f338138bb5e60c` | 64 B | arm | 2026-11-17 09:36:33 | 2026-12-26 04:11:22 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c72a8a6ba6a77222…` shell redirect over telnet to `/tmp/.d`
- `981c28fcd7d23759…` shell redirect over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
