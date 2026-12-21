# Sample family `6fb9eeffd9fd1383`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `6fb9eeffd9fd1383440e7fac60f1001ec4fd0ca287536a9288b8b7f0a7775de2` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-12 18:51:28 UTC |
| Last seen | 2026-12-12 18:53:05 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`7b915f96d672a265ef0ec0a8f8ab971815611142152d26d959fb7f546b46e4bf.zip`](../../7b915f96d672a265ef0ec0a8f8ab971815611142152d26d959fb7f546b46e4bf.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `7b915f96d672a265ef0ec0a8f8ab971815611142152d26d959fb7f546b46e4bf` | 201 B | — | 2026-12-12 18:51:28 | 2026-12-12 18:53:05 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `7b915f96d672a265…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
