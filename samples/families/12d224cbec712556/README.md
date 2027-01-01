# Sample family `12d224cbec712556`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `12d224cbec7125563543b139381d3b805c38d01c34a7e9ccee6e308607a5c37a` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:18:10 UTC |
| Last seen | 2026-12-31 23:18:36 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`894ac6c393ced0bc620ca853f302429bcc028371b576bed93e61d85176f98752.zip`](../../894ac6c393ced0bc620ca853f302429bcc028371b576bed93e61d85176f98752.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `894ac6c393ced0bc620ca853f302429bcc028371b576bed93e61d85176f98752` | 590 B | — | 2026-12-31 23:18:10 | 2026-12-31 23:18:36 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `894ac6c393ced0bc…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
