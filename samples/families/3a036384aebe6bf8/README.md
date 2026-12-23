# Sample family `3a036384aebe6bf8`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `3a036384aebe6bf85630aecd27a2e03dbf7fcc7cfab04af2945c598e0ac31c1f` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-12 22:08:47 UTC |
| Last seen | 2026-12-12 22:08:47 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1210 |

## Archive

- [`5d0cf1a6aa74e6990ded53578098b62184d17ad0d1b74c9af92fb9740c74374f.zip`](../../5d0cf1a6aa74e6990ded53578098b62184d17ad0d1b74c9af92fb9740c74374f.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5d0cf1a6aa74e6990ded53578098b62184d17ad0d1b74c9af92fb9740c74374f` | 161 B | — | 2026-12-12 22:08:47 | 2026-12-12 22:08:47 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5d0cf1a6aa74e699…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Legacy SMB1 Dialect Negotiation

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
