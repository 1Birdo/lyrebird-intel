# Sample family `ed1ceadbf913bbff`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ed1ceadbf913bbfff4415e2c50a574ecfcfb599649f7db01011688292e8519a4` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-25 17:27:54 UTC |
| Last seen | 2026-12-25 17:27:54 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1059, T1190, T1505.003, T1595 |

## Archive

- [`db5943bc22cafe13c665f0d14e8f6e1805d4a3e788a210d775aef6985a8fee01.zip`](../../db5943bc22cafe13c665f0d14e8f6e1805d4a3e788a210d775aef6985a8fee01.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `db5943bc22cafe13c665f0d14e8f6e1805d4a3e788a210d775aef6985a8fee01` | 81 B | — | 2026-12-25 17:27:54 | 2026-12-25 17:27:54 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `db5943bc22cafe13…` redis SET over redis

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
