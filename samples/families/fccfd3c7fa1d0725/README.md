# Sample family `fccfd3c7fa1d0725`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `fccfd3c7fa1d0725bfb20e4bdf52cbfccee81a2158820b1dd9c881ff88ce35e6` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-25 17:27:54 UTC |
| Last seen | 2026-12-25 17:27:54 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1059, T1190, T1505.003, T1595 |

## Archive

- [`9d9e00ddc01121e25d6240a833f543b7768d10be474c147a44714230bd7f5baa.zip`](../../9d9e00ddc01121e25d6240a833f543b7768d10be474c147a44714230bd7f5baa.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `9d9e00ddc01121e25d6240a833f543b7768d10be474c147a44714230bd7f5baa` | 76 B | — | 2026-12-25 17:27:54 | 2026-12-25 17:27:54 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `9d9e00ddc01121e2…` redis SET over redis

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
