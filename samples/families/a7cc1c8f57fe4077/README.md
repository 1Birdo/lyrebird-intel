# Sample family `a7cc1c8f57fe4077`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a7cc1c8f57fe4077f7e466bd30c41099e67fca1974cbe69843bb506d043ed785` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-17 18:55:36 UTC |
| Last seen | 2026-12-17 18:55:36 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`35c3517e2f7dd8af5ed5f2a12c00fa377d5324042bad1165bb88c4162c047bff.zip`](../../35c3517e2f7dd8af5ed5f2a12c00fa377d5324042bad1165bb88c4162c047bff.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `35c3517e2f7dd8af5ed5f2a12c00fa377d5324042bad1165bb88c4162c047bff` | 608 B | — | 2026-12-17 18:55:36 | 2026-12-17 18:55:36 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `35c3517e2f7dd8af…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
