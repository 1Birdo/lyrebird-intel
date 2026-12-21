# Sample family `5bc8272df4d8c4ec`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5bc8272df4d8c4ec3aeacbfa0185b566c1cbb8c656c40b9942fb6c87310d7995` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 20:58:07 UTC |
| Last seen | 2026-12-13 20:58:07 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1059, T1105 |

## Archive

- [`ce5c3a261863e49b9e195c0e8a52e1b0047026f740d621a9a712318ae7eacb62.zip`](../../ce5c3a261863e49b9e195c0e8a52e1b0047026f740d621a9a712318ae7eacb62.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ce5c3a261863e49b9e195c0e8a52e1b0047026f740d621a9a712318ae7eacb62` | 165 B | — | 2026-12-13 20:58:07 | 2026-12-13 20:58:07 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ce5c3a261863e49b…` shell redirect over telnet to `/dev/tcp/149.245.193.89/80`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Reverse / Bind Shell Setup

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
