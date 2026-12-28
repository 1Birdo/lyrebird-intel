# Sample family `c494fff37d83810d`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c494fff37d83810d56d3e694090d74478ced6d3283bd0c27c5a76330772ed2f5` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:23:21 UTC |
| Last seen | 2026-12-26 11:23:21 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`83a805bdb7a60f01d3daa3d655ce4c2c5fcd40afc98266dca604a3387be0dd3a.zip`](../../83a805bdb7a60f01d3daa3d655ce4c2c5fcd40afc98266dca604a3387be0dd3a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `83a805bdb7a60f01d3daa3d655ce4c2c5fcd40afc98266dca604a3387be0dd3a` | 97 B | — | 2026-12-26 11:23:21 | 2026-12-26 11:23:21 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `83a805bdb7a60f01…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
