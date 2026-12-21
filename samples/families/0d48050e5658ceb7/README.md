# Sample family `0d48050e5658ceb7`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `0d48050e5658ceb7b27a89d955f4d9427a280e35659e12bd0fc1c09ee0075416` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 20:56:28 UTC |
| Last seen | 2026-12-13 20:56:28 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1059, T1105 |

## Archive

- [`ec03a56a3cbe5954b542d7d576d72cea809a69e3e002c41ab14086efcf8e71ca.zip`](../../ec03a56a3cbe5954b542d7d576d72cea809a69e3e002c41ab14086efcf8e71ca.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ec03a56a3cbe5954b542d7d576d72cea809a69e3e002c41ab14086efcf8e71ca` | 94 B | — | 2026-12-13 20:56:28 | 2026-12-13 20:56:28 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ec03a56a3cbe5954…` shell redirect over telnet to `/dev/tcp/149.245.193.89/80`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Reverse / Bind Shell Setup

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
