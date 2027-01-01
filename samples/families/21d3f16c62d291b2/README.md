# Sample family `21d3f16c62d291b2`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `21d3f16c62d291b2f12576f872fa9342ed727599f979ccbc60af37c573d3bcce` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:17:26 UTC |
| Last seen | 2026-12-31 23:17:26 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`8a79036b2fce33f34f585b3fd49faf89483498d8623df52fb833370ea86b7688.zip`](../../8a79036b2fce33f34f585b3fd49faf89483498d8623df52fb833370ea86b7688.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `8a79036b2fce33f34f585b3fd49faf89483498d8623df52fb833370ea86b7688` | 422 B | — | 2026-12-31 23:17:26 | 2026-12-31 23:17:26 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `8a79036b2fce33f3…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
