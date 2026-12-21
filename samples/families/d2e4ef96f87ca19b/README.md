# Sample family `d2e4ef96f87ca19b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d2e4ef96f87ca19b9279cbd8a9bf97df9654e1f6539e846c48ac3734daddbeb9` |
| Members | 2 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-13 20:53:56 UTC |
| Last seen | 2026-12-13 20:55:02 UTC |
| Delivering addresses | 2 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1059, T1105 |

## Archive

- [`28dc1ee52638a40bc0e2c54f1aa1162e7f443805b21ad338116e39201345477c.zip`](../../28dc1ee52638a40bc0e2c54f1aa1162e7f443805b21ad338116e39201345477c.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `28dc1ee52638a40bc0e2c54f1aa1162e7f443805b21ad338116e39201345477c` | 10 B | — | 2026-12-13 20:53:56 | 2026-12-13 20:54:28 | published | — |
| `dc1a04f8f9840fa4750da12fe19798a7e7aae634f5ed08c1211e171c123bf8c9` | 10 B | — | 2026-12-13 20:55:02 | 2026-12-13 20:55:02 | variant of `28dc1ee52638a40b…` | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `28dc1ee52638a40b…` shell redirect over telnet to `/root/&3`
- `dc1a04f8f9840fa4…` shell redirect over telnet to `/dev/tcp/149.245.193.89/1995`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Reverse / Bind Shell Setup

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
