# Sample family `cc61c56437670de0`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `cc61c56437670de02bd970811a6b240d1f53bb8c3445581d10ee6027d9d412e5` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-13 21:55:58 UTC |
| Last seen | 2026-12-16 04:43:53 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`ea66986c22b11851d150829053c4b9d8d62c55a8c68d3d2aaff3b45526527579.zip`](../../ea66986c22b11851d150829053c4b9d8d62c55a8c68d3d2aaff3b45526527579.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ea66986c22b11851d150829053c4b9d8d62c55a8c68d3d2aaff3b45526527579` | 8 B | — | 2026-12-13 21:55:58 | 2026-12-16 04:43:53 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ea66986c22b11851…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
