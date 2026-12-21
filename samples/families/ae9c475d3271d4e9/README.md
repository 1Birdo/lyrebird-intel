# Sample family `ae9c475d3271d4e9`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ae9c475d3271d4e9583441548e9e73987b94d07e7202a2605ea4659081cef6c8` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-14 10:49:37 UTC |
| Last seen | 2026-12-14 10:49:37 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`4ececd3dbb1d445788f3b859da9a5e61ee183413fdb005ffd4d38270f4282252.zip`](../../4ececd3dbb1d445788f3b859da9a5e61ee183413fdb005ffd4d38270f4282252.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `4ececd3dbb1d445788f3b859da9a5e61ee183413fdb005ffd4d38270f4282252` | 93 B | — | 2026-12-14 10:49:37 | 2026-12-14 10:49:37 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `4ececd3dbb1d4457…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
