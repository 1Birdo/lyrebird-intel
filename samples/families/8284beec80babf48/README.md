# Sample family `8284beec80babf48`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `8284beec80babf48274e405ba19a990f03d02e8ca9bff8ecfdbcd37a113f24ff` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-25 17:27:54 UTC |
| Last seen | 2026-12-25 17:27:54 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1059, T1105, T1190, T1505.003, T1595 |

## Archive

- [`1a7323b8d999216e3718d4e2fd6ff65720eebdd9cb3fa30f7877daf4a37b59fe.zip`](../../1a7323b8d999216e3718d4e2fd6ff65720eebdd9cb3fa30f7877daf4a37b59fe.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1a7323b8d999216e3718d4e2fd6ff65720eebdd9cb3fa30f7877daf4a37b59fe` | 118 B | — | 2026-12-25 17:27:54 | 2026-12-25 17:27:54 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1a7323b8d999216e…` http POST body over http to `/api/jobs/`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Apache HTTP Server Path Traversal / RCE
- Drupal Form API RCE (Drupalgeddon2)
- Elasticsearch Groovy Sandbox Bypass RCE
- IoT/CPE Firmware Endpoint Probe
- Linksys E-Series tmUnblock Command Injection
- OS Command Injection
- Path Traversal / Local File Inclusion
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
