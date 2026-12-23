# Sample family `df8355b445cfa97a`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `df8355b445cfa97acd6a30fdfb5ccc94b340e6dc086d6d7c1923603d7c1e62fa` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-09 22:26:21 UTC |
| Last seen | 2026-12-23 01:21:39 UTC |
| Delivering addresses | 3 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`ee637c722293880ee8fe966f8470af4c6df61bc3b026a8cc78b58b3c75e7add3.zip`](../../ee637c722293880ee8fe966f8470af4c6df61bc3b026a8cc78b58b3c75e7add3.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ee637c722293880ee8fe966f8470af4c6df61bc3b026a8cc78b58b3c75e7add3` | 33 B | — | 2026-12-09 22:26:21 | 2026-12-23 01:21:39 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ee637c722293880e…` http POST body over http to `/lib/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Admin Panel / phpMyAdmin Probe
- Dropped Webshell Filename Probe
- PHPUnit eval-stdin.php RCE
- Path Traversal / Local File Inclusion
- SQL Injection
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe
- WordPress Login / XML-RPC Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
