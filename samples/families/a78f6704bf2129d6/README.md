# Sample family `a78f6704bf2129d6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `a78f6704bf2129d6427924c3f222b1c09a1090ae09011db69ce887c43e4d6f0b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ZIP/JAR/APK archive |
| First seen | 2026-12-28 04:27:11 UTC |
| Last seen | 2026-12-28 04:27:11 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`6abf9c749ac048e423cd410af6860f79d47773afd4909fe5f4d048a1e1437e7e.zip`](../../6abf9c749ac048e423cd410af6860f79d47773afd4909fe5f4d048a1e1437e7e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `6abf9c749ac048e423cd410af6860f79d47773afd4909fe5f4d048a1e1437e7e` | 927 B | — | 2026-12-28 04:27:11 | 2026-12-28 04:27:11 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `6abf9c749ac048e4…` http POST body over http to `/index.php`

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
