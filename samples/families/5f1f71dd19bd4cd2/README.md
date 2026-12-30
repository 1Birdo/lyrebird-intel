# Sample family `5f1f71dd19bd4cd2`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `5f1f71dd19bd4cd2f6f626ce7172ee3cf574946cf49d5c5d96dde52bd7df09c1` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-30 09:41:44 UTC |
| Last seen | 2026-12-30 09:41:47 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1190, T1595 |

## Archive

- [`f377d9f061d91e6a49e38957bee4322d5e286d7bf07cc1cd02258823a1878222.zip`](../../f377d9f061d91e6a49e38957bee4322d5e286d7bf07cc1cd02258823a1878222.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `f377d9f061d91e6a49e38957bee4322d5e286d7bf07cc1cd02258823a1878222` | 177 B | — | 2026-12-30 09:41:44 | 2026-12-30 09:41:47 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `f377d9f061d91e6a…` http POST body over http to `/vendor/phpunit/phpunit/src/Util/PHP/eval-stdin.php`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- PHPUnit eval-stdin.php RCE
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
