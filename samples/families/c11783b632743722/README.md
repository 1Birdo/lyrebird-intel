# Sample family `c11783b632743722`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c11783b632743722f0354a0d93580b2e4c04d0a797a7f1e8b24a6945b4ab8af3` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-18 20:08:10 UTC |
| Last seen | 2026-12-18 20:08:10 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`3c66d352ee2e1b70722c154d99d43fa57682e292c15bf3edce8c682cf6b0b1ac.zip`](../../3c66d352ee2e1b70722c154d99d43fa57682e292c15bf3edce8c682cf6b0b1ac.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `3c66d352ee2e1b70722c154d99d43fa57682e292c15bf3edce8c682cf6b0b1ac` | 271 B | — | 2026-12-18 20:08:10 | 2026-12-18 20:08:10 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `3c66d352ee2e1b70…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Dropped Webshell Filename Probe
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
