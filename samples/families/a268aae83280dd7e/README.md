# Sample family `a268aae83280dd7e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a268aae83280dd7eab30615f0e2a8f53f8f4ac3c8443291657ea0592c9734247` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | sparc, 32-bit, big-endian, static |
| First seen | 2026-12-22 09:09:05 UTC |
| Last seen | 2026-12-25 12:01:23 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`b28ba2fa2db4bd3dd1743568144e92b229b6dde9ab23e82086ac9d79ae2d2235.zip`](../../b28ba2fa2db4bd3dd1743568144e92b229b6dde9ab23e82086ac9d79ae2d2235.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b28ba2fa2db4bd3dd1743568144e92b229b6dde9ab23e82086ac9d79ae2d2235` | 1,044 B | sparc | 2026-12-22 09:09:05 | 2026-12-25 12:01:23 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b28ba2fa2db4bd3d…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
