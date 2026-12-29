# Sample family `0a5941430a558ad0`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `0a5941430a558ad0f4b7634edd63bc57b2bc2f297cf24c07f2ad5322553bc107` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-29 05:20:15 UTC |
| Last seen | 2026-12-29 05:20:15 UTC |
| Delivering addresses | 1 |
| Delivery | redis EVAL |
| VirusTotal | not looked up |
| ATT&CK | T1190 |

## Archive

- [`25b9731215f03f20ccf4cf60c80ac171967cded5725daebdf233aff35cd86104.zip`](../../25b9731215f03f20ccf4cf60c80ac171967cded5725daebdf233aff35cd86104.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `25b9731215f03f20ccf4cf60c80ac171967cded5725daebdf233aff35cd86104` | 198 B | — | 2026-12-29 05:20:15 | 2026-12-29 05:20:15 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `25b9731215f03f20…` redis EVAL over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
