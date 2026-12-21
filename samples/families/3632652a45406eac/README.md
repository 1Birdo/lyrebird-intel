# Sample family `3632652a45406eac`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `3632652a45406eaccd6829eec704406c64b5c852731c68c3a451df701dfd985f` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 20:58:02 UTC |
| Last seen | 2026-12-13 20:58:02 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1059, T1105 |

## Archive

- [`cf3fc5b171e382583973e07f6e5d944bd9f7439163db4ff32c23ceb7f742d340.zip`](../../cf3fc5b171e382583973e07f6e5d944bd9f7439163db4ff32c23ceb7f742d340.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `cf3fc5b171e382583973e07f6e5d944bd9f7439163db4ff32c23ceb7f742d340` | 105 B | — | 2026-12-13 20:58:02 | 2026-12-13 20:58:02 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `cf3fc5b171e38258…` shell redirect over telnet to `/dev/tcp/149.245.193.89/80`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Reverse / Bind Shell Setup

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
