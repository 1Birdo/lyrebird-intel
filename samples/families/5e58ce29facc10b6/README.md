# Sample family `5e58ce29facc10b6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5e58ce29facc10b69dc51814db8ebdd095ce7f75076999aa7bae739ff474ae7f` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-09 18:28:57 UTC |
| Last seen | 2026-12-13 13:16:33 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`83db3c9fccd35780dda8f30ea780aefb24af2f3ebdeecb0692549c5e89268ff7.zip`](../../83db3c9fccd35780dda8f30ea780aefb24af2f3ebdeecb0692549c5e89268ff7.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `83db3c9fccd35780dda8f30ea780aefb24af2f3ebdeecb0692549c5e89268ff7` | 24 B | — | 2026-12-09 18:28:57 | 2026-12-13 13:16:33 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `83db3c9fccd35780…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
