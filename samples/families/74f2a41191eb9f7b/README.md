# Sample family `74f2a41191eb9f7b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `74f2a41191eb9f7b41182e53fbde0d1b064230bcc05b5ab3233487159c145764` |
| Members | 2 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2027-01-01 12:44:27 UTC |
| Last seen | 2027-01-01 12:54:41 UTC |
| Delivering addresses | 2 |
| Delivery | redis LPUSH |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`8bc5f517b9a63dde64525cdedc109ac5b31df942f97ea5aa38c688259cd09abb.zip`](../../8bc5f517b9a63dde64525cdedc109ac5b31df942f97ea5aa38c688259cd09abb.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `67431767d87ef18d93dfcbcbecd0f9d4d60f840831024186f16cfeadbe1ced81` | 354 B | — | 2027-01-01 12:44:27 | 2027-01-01 12:44:27 | variant of `8bc5f517b9a63dde…` | — |
| `8bc5f517b9a63dde64525cdedc109ac5b31df942f97ea5aa38c688259cd09abb` | 355 B | — | 2027-01-01 12:54:41 | 2027-01-01 12:54:41 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `67431767d87ef18d…` redis LPUSH over redis
- `8bc5f517b9a63dde…` redis LPUSH over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
