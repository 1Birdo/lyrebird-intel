# Sample family `7c7de9a4fdc11b8a`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `7c7de9a4fdc11b8a1c4ede7349c2bc3215aa0f342a34dad35a583bab9f44629c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:10 UTC |
| Last seen | 2026-12-28 04:27:10 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`e39e52b00f24c650bb634ec20d86e5cc0aa628d0341f35cc93d52e27956f8e55.zip`](../../e39e52b00f24c650bb634ec20d86e5cc0aa628d0341f35cc93d52e27956f8e55.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `e39e52b00f24c650bb634ec20d86e5cc0aa628d0341f35cc93d52e27956f8e55` | 929 B | — | 2026-12-28 04:27:10 | 2026-12-28 04:27:10 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `e39e52b00f24c650…` http POST body over http to `/index.php`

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
