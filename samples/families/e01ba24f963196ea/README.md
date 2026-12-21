# Sample family `e01ba24f963196ea`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `e01ba24f963196eaf80f04b5310fe0b29060835664dd0b42770e1d80105302df` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-06 08:57:20 UTC |
| Last seen | 2026-12-06 08:57:20 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`97964b43c8d05f78caf59012f9abdda0d7d7ec7deba7132822750e8c8f9daf82.zip`](../../97964b43c8d05f78caf59012f9abdda0d7d7ec7deba7132822750e8c8f9daf82.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `97964b43c8d05f78caf59012f9abdda0d7d7ec7deba7132822750e8c8f9daf82` | 846 B | — | 2026-12-06 08:57:20 | 2026-12-06 08:57:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `97964b43c8d05f78…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
