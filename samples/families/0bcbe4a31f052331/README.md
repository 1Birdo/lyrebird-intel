# Sample family `0bcbe4a31f052331`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `0bcbe4a31f0523318e42add7cf23c9913d777f003736f78f75fbb246e696c19a` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:10 UTC |
| Last seen | 2026-12-28 04:27:10 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`0e52dc5529c50e60224fa14274ee1b413b2fda0e5310732ee8e27886c8d0fe3b.zip`](../../0e52dc5529c50e60224fa14274ee1b413b2fda0e5310732ee8e27886c8d0fe3b.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `0e52dc5529c50e60224fa14274ee1b413b2fda0e5310732ee8e27886c8d0fe3b` | 929 B | — | 2026-12-28 04:27:10 | 2026-12-28 04:27:10 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `0e52dc5529c50e60…` http POST body over http to `/index.php`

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
