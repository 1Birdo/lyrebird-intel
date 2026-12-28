# Sample family `3a66642a2aa44c03`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `3a66642a2aa44c03a9ffd4cc0bbbdafbd9c4468c4c359c14c676f36c654ed788` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-17 15:38:20 UTC |
| Last seen | 2026-12-17 15:38:20 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`6a844deacadccb61a4a9da3ee1d047c9fe059c3f415f0f8ae299da5310f59470.zip`](../../6a844deacadccb61a4a9da3ee1d047c9fe059c3f415f0f8ae299da5310f59470.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `6a844deacadccb61a4a9da3ee1d047c9fe059c3f415f0f8ae299da5310f59470` | 841 B | — | 2026-12-17 15:38:20 | 2026-12-17 15:38:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `6a844deacadccb61…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Dropped Webshell Filename Probe
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
