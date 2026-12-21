# Sample family `386250cd4b0dcdbe`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `386250cd4b0dcdbedcdbc1907ee989313dcb423688faa15796155585204e0633` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-13 21:50:32 UTC |
| Last seen | 2026-12-13 21:50:32 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`98c1444d3e839e95d28008b7444de893e30ca3420040b8d8857f901541bb9485.zip`](../../98c1444d3e839e95d28008b7444de893e30ca3420040b8d8857f901541bb9485.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `98c1444d3e839e95d28008b7444de893e30ca3420040b8d8857f901541bb9485` | 854 B | — | 2026-12-13 21:50:32 | 2026-12-13 21:50:32 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `98c1444d3e839e95…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
