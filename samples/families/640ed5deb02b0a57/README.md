# Sample family `640ed5deb02b0a57`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `640ed5deb02b0a575dd43673f69503a25d1edcab0ac56bcb916574317854def7` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-06 14:16:04 UTC |
| Last seen | 2026-12-15 05:39:39 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105 |

## Archive

- [`bc23ee7926d48e32b366c2168a339c7748fc893db2fd355c93afa6fce12d4e32.zip`](../../bc23ee7926d48e32b366c2168a339c7748fc893db2fd355c93afa6fce12d4e32.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `bc23ee7926d48e32b366c2168a339c7748fc893db2fd355c93afa6fce12d4e32` | 819,199 B | x86_64 | 2026-12-06 14:16:04 | 2026-12-15 05:39:39 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `bc23ee7926d48e32…` shell redirect over ssh to `/tmp/astats`
  - command: `cd /dev/shm \|\| cd /tmp \|\| cd /var/run \|\| cd /mnt \|\| cd /root \|\| cd / && cat > astats`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
