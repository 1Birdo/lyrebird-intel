# Sample family `365a4358b8dd80e6`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `365a4358b8dd80e6e1765baf769bfb71bcfd339c8d6dd5fef65a8e2d2f5a8579` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-23 15:02:17 UTC |
| Last seen | 2026-12-23 15:02:17 UTC |
| Delivering addresses | 1 |
| Delivery | http POST body |
| VirusTotal | not looked up |
| ATT&CK | T1105 |

## Archive

- [`61307def836c818c372d00da0cc45eff186e899e16fe76bc39e1991bddc60ef5.zip`](../../61307def836c818c372d00da0cc45eff186e899e16fe76bc39e1991bddc60ef5.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `61307def836c818c372d00da0cc45eff186e899e16fe76bc39e1991bddc60ef5` | 48 B | — | 2026-12-23 15:02:17 | 2026-12-23 15:02:17 | published | unknown to VirusTotal |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `61307def836c818c…` http POST body over http to `/LAPI/V1.0/PTZ/CustomProtocal/Configuration`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
