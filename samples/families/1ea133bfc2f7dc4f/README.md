# Sample family `1ea133bfc2f7dc4f`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `1ea133bfc2f7dc4f93b464b4172bea7b9f731ab98c1dcd25e0d2932b426b6542` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-10 01:52:59 UTC |
| Last seen | 2026-12-10 01:52:59 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`87e0f20087e7abb2b5146b2cd2fd1633103e3532f243cfcecac9aadceb8437b8.zip`](../../87e0f20087e7abb2b5146b2cd2fd1633103e3532f243cfcecac9aadceb8437b8.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `87e0f20087e7abb2b5146b2cd2fd1633103e3532f243cfcecac9aadceb8437b8` | 104 B | — | 2026-12-10 01:52:59 | 2026-12-10 01:52:59 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `87e0f20087e7abb2…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
