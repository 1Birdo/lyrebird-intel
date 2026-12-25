# Sample family `a293b8a619adf635`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a293b8a619adf635ce47e9fd0ebdd0d0aee34bb9f50b8329663bbe409132f194` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-25 17:27:54 UTC |
| Last seen | 2026-12-25 17:27:54 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1059, T1105, T1190, T1505.003, T1595 |

## Archive

- [`ab9169e6a856bb878e7d371cb94ea1e370a68f08b3da9d5756528a9e5a3bd764.zip`](../../ab9169e6a856bb878e7d371cb94ea1e370a68f08b3da9d5756528a9e5a3bd764.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ab9169e6a856bb878e7d371cb94ea1e370a68f08b3da9d5756528a9e5a3bd764` | 67 B | — | 2026-12-25 17:27:54 | 2026-12-25 17:27:54 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ab9169e6a856bb87…` http POST body over http to `/lib/phpunit/phpunit/src/Util/PHP/eval-stdin.php`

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
