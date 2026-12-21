# Sample family `597f5f4f210da7a8`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `597f5f4f210da7a85264e4eed59ff6b3d0cff5ee28ce8eaebaeef66314ef3b2c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-11-25 17:46:58 UTC |
| Last seen | 2026-12-09 09:54:55 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105 |

## Archive

- [`d4d7fbd24aeb0ca9217419f2160648b4e7229f5fa32a556e739e2051bafec1b2.zip`](../../d4d7fbd24aeb0ca9217419f2160648b4e7229f5fa32a556e739e2051bafec1b2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d4d7fbd24aeb0ca9217419f2160648b4e7229f5fa32a556e739e2051bafec1b2` | 884,736 B | x86_64 | 2026-11-25 17:46:58 | 2026-12-09 09:54:55 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d4d7fbd24aeb0ca9…` shell redirect over ssh to `/tmp/astats`
  - command: `cd /dev/shm \|\| cd /tmp \|\| cd /var/run \|\| cd /mnt \|\| cd /root \|\| cd / && cat > astats`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
