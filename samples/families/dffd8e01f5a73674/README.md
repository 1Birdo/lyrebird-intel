# Sample family `dffd8e01f5a73674`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `dffd8e01f5a736746285b2e4c7a3dcd2f82649b622c9a2a48490ceb9b12c02a1` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-06 04:47:18 UTC |
| Last seen | 2026-12-06 04:47:50 UTC |
| Delivering addresses | 1 |
| Delivery | http GET body |
| VirusTotal | 0/76 engines |
| ATT&CK | T1059, T1105, T1190, T1505.003 |

## Archive

- [`39fb1ae987e5b03e4e0c6e98fdb53f1257735acf23808833c7017830731ddde0.zip`](../../39fb1ae987e5b03e4e0c6e98fdb53f1257735acf23808833c7017830731ddde0.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `39fb1ae987e5b03e4e0c6e98fdb53f1257735acf23808833c7017830731ddde0` | 33 B | — | 2026-12-06 04:47:18 | 2026-12-06 04:47:50 | published | 0/76 |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `39fb1ae987e5b03e…` http GET body over http to `/laravel/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php`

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
