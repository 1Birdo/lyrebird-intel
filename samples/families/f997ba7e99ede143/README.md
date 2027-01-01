# Sample family `f997ba7e99ede143`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `f997ba7e99ede143967c074eeb872e529efb90c2959b6fefb27980f445c8bbea` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-31 23:19:38 UTC |
| Last seen | 2026-12-31 23:19:38 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`9871c3a185a040ea95394e454a3a91f68a5d90c37a30ab296d4d8526fab298a1.zip`](../../9871c3a185a040ea95394e454a3a91f68a5d90c37a30ab296d4d8526fab298a1.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `9871c3a185a040ea95394e454a3a91f68a5d90c37a30ab296d4d8526fab298a1` | 820 B | — | 2026-12-31 23:19:38 | 2026-12-31 23:19:38 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `9871c3a185a040ea…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
