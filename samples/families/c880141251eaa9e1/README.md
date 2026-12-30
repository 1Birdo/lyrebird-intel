# Sample family `c880141251eaa9e1`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c880141251eaa9e17519236d654da599091639bcb5d570119809fa5a6775005c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-30 09:40:41 UTC |
| Last seen | 2026-12-30 09:40:44 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`f7a61215fa66c1f2905a37197afaafaa62486f3169e125283fb524b3ca3e98cb.zip`](../../f7a61215fa66c1f2905a37197afaafaa62486f3169e125283fb524b3ca3e98cb.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `f7a61215fa66c1f2905a37197afaafaa62486f3169e125283fb524b3ca3e98cb` | 45 B | — | 2026-12-30 09:40:41 | 2026-12-30 09:40:44 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `f7a61215fa66c1f2…` http POST body over http to `/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- PHPUnit eval-stdin.php RCE
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
