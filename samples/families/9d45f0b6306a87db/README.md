# Sample family `9d45f0b6306a87db`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `9d45f0b6306a87db06477f1948107aa07223887028169c30200fd4684f469a67` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-10 10:34:23 UTC |
| Last seen | 2026-12-10 10:34:23 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1190 |

## Archive

- [`d9e25aa475f866684551bd0d041210551bd2927249b3bc58e2247e66cb7393c2.zip`](../../d9e25aa475f866684551bd0d041210551bd2927249b3bc58e2247e66cb7393c2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d9e25aa475f866684551bd0d041210551bd2927249b3bc58e2247e66cb7393c2` | 74 B | — | 2026-12-10 10:34:23 | 2026-12-10 10:34:23 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d9e25aa475f86668…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
