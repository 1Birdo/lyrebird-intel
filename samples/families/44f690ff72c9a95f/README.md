# Sample family `44f690ff72c9a95f`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `44f690ff72c9a95f9211170ab0f6bdfe51d96699ec27bfd57d80d484f290bc04` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 18:48:35 UTC |
| Last seen | 2026-12-15 18:48:35 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`d0d09ea0a2515cbdd0c18527b108e28e23edf8420f9c0d3ab303f597bec9e89e.zip`](../../d0d09ea0a2515cbdd0c18527b108e28e23edf8420f9c0d3ab303f597bec9e89e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d0d09ea0a2515cbdd0c18527b108e28e23edf8420f9c0d3ab303f597bec9e89e` | 684 B | — | 2026-12-15 18:48:35 | 2026-12-15 18:48:35 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d0d09ea0a2515cbd…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
