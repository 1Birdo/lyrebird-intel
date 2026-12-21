# Sample family `c4dcbc50f1b97614`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c4dcbc50f1b9761463e32f8c0cb4b2099490f4c2bee8a11ee828ac9ea685f398` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-10 03:46:17 UTC |
| Last seen | 2026-12-10 03:46:17 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`43f1b0ecf4b735fb75652377b0fb063b3f1575ae6dcb04148cd6e64c12a522c0.zip`](../../43f1b0ecf4b735fb75652377b0fb063b3f1575ae6dcb04148cd6e64c12a522c0.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `43f1b0ecf4b735fb75652377b0fb063b3f1575ae6dcb04148cd6e64c12a522c0` | 448 B | — | 2026-12-10 03:46:17 | 2026-12-10 03:46:17 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `43f1b0ecf4b735fb…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
