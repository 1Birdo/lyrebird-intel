# Sample family `b7ce8e6d141a2be1`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `b7ce8e6d141a2be16b7663cbc33b44baa6a2c82660533cf480a1f892c51ab69c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:09 UTC |
| Last seen | 2026-12-28 04:27:09 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`e453c281c3c0603d55518c0ba187cf3dda6ae7d896e7101e98e00208c5d92ab4.zip`](../../e453c281c3c0603d55518c0ba187cf3dda6ae7d896e7101e98e00208c5d92ab4.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `e453c281c3c0603d55518c0ba187cf3dda6ae7d896e7101e98e00208c5d92ab4` | 931 B | — | 2026-12-28 04:27:09 | 2026-12-28 04:27:09 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `e453c281c3c0603d…` http POST body over http to `/index.php`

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
