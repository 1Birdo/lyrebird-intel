# Sample family `0d7b3de0509956bb`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `0d7b3de0509956bb60de120da97f79ed1f576889944d0366ad28d761952a36ba` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 14:56:59 UTC |
| Last seen | 2026-12-13 14:56:59 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190, T1595 |

## Archive

- [`9b05082d1d5b6048d73a5f3c699fd219b170fff0c4c2a04ef17c50fa1af28c48.zip`](../../9b05082d1d5b6048d73a5f3c699fd219b170fff0c4c2a04ef17c50fa1af28c48.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `9b05082d1d5b6048d73a5f3c699fd219b170fff0c4c2a04ef17c50fa1af28c48` | 106 B | — | 2026-12-13 14:56:59 | 2026-12-13 14:56:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `9b05082d1d5b6048…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
