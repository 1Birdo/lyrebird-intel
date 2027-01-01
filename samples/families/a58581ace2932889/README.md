# Sample family `a58581ace2932889`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a58581ace2932889dde167111d8750f7f057e605bd87db193d2db0dbad9a3173` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:38 UTC |
| Last seen | 2026-12-31 23:19:38 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`5a11267c9a671ae693c46a75625ac8b280a5938f7607605790a28249ee3f70b8.zip`](../../5a11267c9a671ae693c46a75625ac8b280a5938f7607605790a28249ee3f70b8.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5a11267c9a671ae693c46a75625ac8b280a5938f7607605790a28249ee3f70b8` | 819 B | — | 2026-12-31 23:19:38 | 2026-12-31 23:19:38 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5a11267c9a671ae6…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
