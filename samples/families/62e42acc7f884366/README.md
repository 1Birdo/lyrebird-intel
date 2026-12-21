# Sample family `62e42acc7f884366`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `62e42acc7f88436619d641583d16dc8fc3c0ff61b588b525be0a37310c31d149` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-06 15:45:59 UTC |
| Last seen | 2026-12-06 15:45:59 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`ef1f5de3f7a4116d6e52d3a363f6b22963931acf48f9d2f579e3a3e159cdd83d.zip`](../../ef1f5de3f7a4116d6e52d3a363f6b22963931acf48f9d2f579e3a3e159cdd83d.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ef1f5de3f7a4116d6e52d3a363f6b22963931acf48f9d2f579e3a3e159cdd83d` | 1,435 B | — | 2026-12-06 15:45:59 | 2026-12-06 15:45:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ef1f5de3f7a4116d…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
