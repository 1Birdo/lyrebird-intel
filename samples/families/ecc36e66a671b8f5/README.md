# Sample family `ecc36e66a671b8f5`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ecc36e66a671b8f5564e53db8461ff005d46ad6ec1af09340cb44d800ca4b88b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-12 02:09:15 UTC |
| Last seen | 2026-12-12 02:09:15 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105 |

## Archive

- [`834c994cd6a3ced2a46617a3f4a6d5fbebd309b77cef515585673840363ae503.zip`](../../834c994cd6a3ced2a46617a3f4a6d5fbebd309b77cef515585673840363ae503.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `834c994cd6a3ced2a46617a3f4a6d5fbebd309b77cef515585673840363ae503` | 786,432 B | x86_64 | 2026-12-12 02:09:15 | 2026-12-12 02:09:15 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `834c994cd6a3ced2…` shell redirect over ssh to `/tmp/astats`
  - command: `cd /dev/shm \|\| cd /tmp \|\| cd /var/run \|\| cd /mnt \|\| cd /root \|\| cd / && cat > astats`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
