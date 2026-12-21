# Sample family `5dab02e7e9f06bf2`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5dab02e7e9f06bf2e856d1cca171e203d8b2d85eef4d39ca8fd7b85c5a11d211` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-08 19:54:25 UTC |
| Last seen | 2026-12-18 21:24:40 UTC |
| Delivering addresses | 19 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105 |

## Archive

- [`d515b78dcc76a0345a7d56b68e147baa62cd25c8a08413c3d3d9d9f33f643e25.zip`](../../d515b78dcc76a0345a7d56b68e147baa62cd25c8a08413c3d3d9d9f33f643e25.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d515b78dcc76a0345a7d56b68e147baa62cd25c8a08413c3d3d9d9f33f643e25` | 1,048,576 B | x86_64 | 2026-12-08 19:54:25 | 2026-12-18 21:24:40 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d515b78dcc76a034…` shell redirect over ssh to `/tmp/astats`
  - command: `cd /dev/shm \|\| cd /tmp \|\| cd /var/run \|\| cd /mnt \|\| cd /root \|\| cd / && cat > astats`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
