# Sample family `9562c2861cf51982`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `9562c2861cf5198286b51d98ebfe641878348d402d3bff086b49c04399d3d5c7` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | ppc, 32-bit, big-endian, static |
| First seen | 2026-12-25 10:05:22 UTC |
| Last seen | 2026-12-25 11:35:29 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`4b5c4977328a070240fb8173604538b4d93ea44d7a9a12fc23b3daba5d2669eb.zip`](../../4b5c4977328a070240fb8173604538b4d93ea44d7a9a12fc23b3daba5d2669eb.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `4b5c4977328a070240fb8173604538b4d93ea44d7a9a12fc23b3daba5d2669eb` | 1,048 B | ppc | 2026-12-25 10:05:22 | 2026-12-25 11:35:29 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `4b5c4977328a0702…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
