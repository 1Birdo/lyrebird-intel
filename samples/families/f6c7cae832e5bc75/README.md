# Sample family `f6c7cae832e5bc75`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `f6c7cae832e5bc75a0f753e77e0c15474753608671f6a6b5ed57819c1bba7ef5` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:37 UTC |
| Last seen | 2026-12-31 23:19:37 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`7f56672b9c172f8031ed4475c7c324a43b596f8af13f52e75e5ff7796fd687e5.zip`](../../7f56672b9c172f8031ed4475c7c324a43b596f8af13f52e75e5ff7796fd687e5.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `7f56672b9c172f8031ed4475c7c324a43b596f8af13f52e75e5ff7796fd687e5` | 836 B | — | 2026-12-31 23:19:37 | 2026-12-31 23:19:37 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `7f56672b9c172f80…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
