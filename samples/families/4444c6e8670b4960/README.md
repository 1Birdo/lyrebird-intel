# Sample family `4444c6e8670b4960`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `4444c6e8670b496099d1e4e60be081d6c62745a2015b2a20b40406d4ae15a608` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-06 21:27:41 UTC |
| Last seen | 2026-12-06 21:27:41 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105 |

## Archive

- [`ed968e840d10d2d313a870bc131a4e2c311d7ad09bdf32b3418147221f51a6e2.zip`](../../ed968e840d10d2d313a870bc131a4e2c311d7ad09bdf32b3418147221f51a6e2.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ed968e840d10d2d313a870bc131a4e2c311d7ad09bdf32b3418147221f51a6e2` | 5 B | — | 2026-12-06 21:27:41 | 2026-12-06 21:27:41 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ed968e840d10d2d3…` http POST body over http to `/LAPI/V1.0/PTZ/CustomProtocal/Configuration`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
