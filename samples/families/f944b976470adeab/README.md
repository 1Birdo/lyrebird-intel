# Sample family `f944b976470adeab`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `f944b976470adeab79ba09e021704d6d268864c6bfc430bc8fde4933d9165250` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-12 19:48:11 UTC |
| Last seen | 2026-12-12 21:35:37 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190, T1595 |

## Archive

- [`03020da191e12bf57efdf02b0b4e59f2c2ce47342768057b424149bdb7ba654d.zip`](../../03020da191e12bf57efdf02b0b4e59f2c2ce47342768057b424149bdb7ba654d.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `03020da191e12bf57efdf02b0b4e59f2c2ce47342768057b424149bdb7ba654d` | 86 B | — | 2026-12-12 19:48:11 | 2026-12-12 21:35:37 | published | unknown to VirusTotal |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `03020da191e12bf5…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
