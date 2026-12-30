# Sample family `ad4864b3897f6405`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ad4864b3897f64051b9d4f883bead9b1645d33fa99d5b5dbbd93b85c02d297f0` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 20:28:49 UTC |
| Last seen | 2026-12-29 20:28:49 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1105, T1190 |

## Archive

- [`84ce0c6fff687fb99ab17dd263c77fd41aed2d71c60674c4a9561d66f41a166f.zip`](../../84ce0c6fff687fb99ab17dd263c77fd41aed2d71c60674c4a9561d66f41a166f.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `84ce0c6fff687fb99ab17dd263c77fd41aed2d71c60674c4a9561d66f41a166f` | 88 B | — | 2026-12-29 20:28:49 | 2026-12-29 20:28:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `84ce0c6fff687fb9…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
