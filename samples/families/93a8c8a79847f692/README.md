# Sample family `93a8c8a79847f692`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `93a8c8a79847f692902b000553007e8dc91718a4c6584ce9761efdd408b78b47` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-16 05:47:06 UTC |
| Last seen | 2026-12-16 05:47:06 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`1088df7265898e910f475c427ae93799ce709805075dc9d2dcfdc54703ab7c89.zip`](../../1088df7265898e910f475c427ae93799ce709805075dc9d2dcfdc54703ab7c89.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1088df7265898e910f475c427ae93799ce709805075dc9d2dcfdc54703ab7c89` | 24 B | — | 2026-12-16 05:47:06 | 2026-12-16 05:47:06 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1088df7265898e91…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
