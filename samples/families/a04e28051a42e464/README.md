# Sample family `a04e28051a42e464`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a04e28051a42e46468fcdb4b27b0212c1606a738295ea35772a955494f5ca5e8` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-26 11:24:14 UTC |
| Last seen | 2026-12-26 11:24:59 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`de0a92e6bebd9b84f9619b65a9899c779fe6bfd2df0ead7a2d3573c34ca5a609.zip`](../../de0a92e6bebd9b84f9619b65a9899c779fe6bfd2df0ead7a2d3573c34ca5a609.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `de0a92e6bebd9b84f9619b65a9899c779fe6bfd2df0ead7a2d3573c34ca5a609` | 98 B | — | 2026-12-26 11:24:14 | 2026-12-26 11:24:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `de0a92e6bebd9b84…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
