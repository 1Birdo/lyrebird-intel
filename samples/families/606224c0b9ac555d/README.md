# Sample family `606224c0b9ac555d`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `606224c0b9ac555d8da3a7746cb84647021465b31558411e9c2fa5fc58d1df5e` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-27 19:13:35 UTC |
| Last seen | 2026-12-28 16:27:41 UTC |
| Delivering addresses | 6 |
| Delivery | redis command |
| VirusTotal | not looked up |
| ATT&CK | T1190 |

## Archive

- [`5f3e8097072e33ba1213a04b00e472fb62987503dd68c5b5194ef5d52a7a4a63.zip`](../../5f3e8097072e33ba1213a04b00e472fb62987503dd68c5b5194ef5d52a7a4a63.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5f3e8097072e33ba1213a04b00e472fb62987503dd68c5b5194ef5d52a7a4a63` | 699 B | — | 2026-12-27 19:13:35 | 2026-12-28 16:27:41 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5f3e8097072e33ba…` redis command over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
