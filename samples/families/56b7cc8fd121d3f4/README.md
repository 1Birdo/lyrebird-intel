# Sample family `56b7cc8fd121d3f4`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `56b7cc8fd121d3f460eb913ca1bdabb4b804c516520d570aca96411013d1653c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-08 02:50:36 UTC |
| Last seen | 2026-12-08 02:50:36 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`1e4e40fea67a8826cae66f7a3fa7a8cbd9a91c03e3d5c149765fbbd10b0c0276.zip`](../../1e4e40fea67a8826cae66f7a3fa7a8cbd9a91c03e3d5c149765fbbd10b0c0276.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1e4e40fea67a8826cae66f7a3fa7a8cbd9a91c03e3d5c149765fbbd10b0c0276` | 855 B | — | 2026-12-08 02:50:36 | 2026-12-08 02:50:36 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1e4e40fea67a8826…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
