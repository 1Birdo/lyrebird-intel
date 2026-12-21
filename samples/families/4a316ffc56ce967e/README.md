# Sample family `4a316ffc56ce967e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `4a316ffc56ce967e475a13f48d5401b11be370c68ac9899646f47b46daf12f11` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-14 19:06:05 UTC |
| Last seen | 2026-12-14 19:06:05 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`5bafbeb2428305601fcfc9f28f2c61fd29f182166c2a790a2702cac37bc4038a.zip`](../../5bafbeb2428305601fcfc9f28f2c61fd29f182166c2a790a2702cac37bc4038a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `5bafbeb2428305601fcfc9f28f2c61fd29f182166c2a790a2702cac37bc4038a` | 386 B | — | 2026-12-14 19:06:05 | 2026-12-14 19:06:05 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `5bafbeb242830560…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
