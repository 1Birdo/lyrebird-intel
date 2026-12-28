# Sample family `ff92376bad624744`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ff92376bad624744b636630ee3e60a40eb6479adc2a974fbb4c6d85b03946be1` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-17 15:38:20 UTC |
| Last seen | 2026-12-17 15:38:20 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`ed57441c62aea5ffc37c9f184eef249a9e236ddd3bad9fe6ec7d5db8a794ce7c.zip`](../../ed57441c62aea5ffc37c9f184eef249a9e236ddd3bad9fe6ec7d5db8a794ce7c.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `ed57441c62aea5ffc37c9f184eef249a9e236ddd3bad9fe6ec7d5db8a794ce7c` | 430 B | — | 2026-12-17 15:38:20 | 2026-12-17 15:38:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `ed57441c62aea5ff…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Dropped Webshell Filename Probe
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
