# Sample family `8413ca0cf23d9a6f`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `8413ca0cf23d9a6fa0e67bb6663fe1c4d927606ae15f12881cfd9b50315733a3` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:12 UTC |
| Last seen | 2026-12-28 04:27:12 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`c51136ebfa945e8762c298969fb55044f729f57b63376dca17d10b4a1f83d8a9.zip`](../../c51136ebfa945e8762c298969fb55044f729f57b63376dca17d10b4a1f83d8a9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c51136ebfa945e8762c298969fb55044f729f57b63376dca17d10b4a1f83d8a9` | 967 B | — | 2026-12-28 04:27:12 | 2026-12-28 04:27:12 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c51136ebfa945e87…` http POST body over http to `/index.php`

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
