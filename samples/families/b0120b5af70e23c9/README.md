# Sample family `b0120b5af70e23c9`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `b0120b5af70e23c91ef5bf240534b0dbe04c9f7a2ce0b543e7e4fdf9ff5b242f` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-06 04:47:12 UTC |
| Last seen | 2026-12-13 22:34:49 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1059, T1105, T1190, T1505.003 |

## Archive

- [`76ac14ec459aa4237f67fe23f8e970ee37569412fa624ab9094aee3a006cb83a.zip`](../../76ac14ec459aa4237f67fe23f8e970ee37569412fa624ab9094aee3a006cb83a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `76ac14ec459aa4237f67fe23f8e970ee37569412fa624ab9094aee3a006cb83a` | 229 B | — | 2026-12-06 04:47:12 | 2026-12-13 22:34:49 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `76ac14ec459aa423…` http POST body over http to `/test.hello`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Apache HTTP Server Path Traversal / RCE
- OS Command Injection
- PHP-CGI Argument Injection RCE
- PHPUnit eval-stdin.php RCE
- Path Traversal / Local File Inclusion
- Webshell Upload / PHP Code Injection

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
