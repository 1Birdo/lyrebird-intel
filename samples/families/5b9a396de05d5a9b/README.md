# Sample family `5b9a396de05d5a9b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5b9a396de05d5a9bdd1f340a44c84056ce86826d82c6c2f6f6a55637baa07d81` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | arm, 32-bit, little-endian, static |
| First seen | 2026-12-03 10:53:40 UTC |
| Last seen | 2026-12-21 08:28:07 UTC |
| Delivering addresses | 9 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1105 |

## Archive

- [`381b0255fab72feb258eec5b0efb22554e739d1018a2ee8f01039a81793e0532.zip`](../../381b0255fab72feb258eec5b0efb22554e739d1018a2ee8f01039a81793e0532.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `381b0255fab72feb258eec5b0efb22554e739d1018a2ee8f01039a81793e0532` | 1,048,576 B | arm | 2026-12-03 10:53:40 | 2026-12-21 08:28:07 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `381b0255fab72feb…` shell redirect over ssh to `/sbin/apcid`
  - command: `scp -t /sbin/apcid`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
