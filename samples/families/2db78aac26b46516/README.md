# Sample family `2db78aac26b46516`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `2db78aac26b46516ace8b2d3f012201519db9776cdb15a63c335f335d0ca9d64` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:12 UTC |
| Last seen | 2026-12-28 04:27:12 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`2f537e8902dc649e8ff19c6a904eb6c717ea4e846b6ebdd6ba4f540ec7c078f3.zip`](../../2f537e8902dc649e8ff19c6a904eb6c717ea4e846b6ebdd6ba4f540ec7c078f3.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `2f537e8902dc649e8ff19c6a904eb6c717ea4e846b6ebdd6ba4f540ec7c078f3` | 965 B | — | 2026-12-28 04:27:12 | 2026-12-28 04:27:12 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `2f537e8902dc649e…` http POST body over http to `/index.php`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Admin Panel / phpMyAdmin Probe
- Dropped Webshell Filename Probe
- PHPUnit eval-stdin.php RCE
- Path Traversal / Local File Inclusion
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
