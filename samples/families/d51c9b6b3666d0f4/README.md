# Sample family `d51c9b6b3666d0f4`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d51c9b6b3666d0f4da183d31ee976b11de8b37486efa1042f3b11be1acc44cb0` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-06 01:58:21 UTC |
| Last seen | 2026-12-06 01:58:21 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`13d48b1211fccf32107561db348408061239d14354da871d51d50652e5f21cd6.zip`](../../13d48b1211fccf32107561db348408061239d14354da871d51d50652e5f21cd6.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `13d48b1211fccf32107561db348408061239d14354da871d51d50652e5f21cd6` | 144 B | — | 2026-12-06 01:58:21 | 2026-12-06 01:58:21 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `13d48b1211fccf32…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
