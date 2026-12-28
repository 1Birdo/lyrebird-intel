# Sample family `22b5fe6bd82e807b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `22b5fe6bd82e807b73b198724ab9fc0e2bfc831228e44a86311b6305f0741b7c` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-17 15:38:20 UTC |
| Last seen | 2026-12-17 15:38:20 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`b7542d1d3f1664799e599e1bf5f1caa3a23436b3d91a8eecd86deb955d98189a.zip`](../../b7542d1d3f1664799e599e1bf5f1caa3a23436b3d91a8eecd86deb955d98189a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b7542d1d3f1664799e599e1bf5f1caa3a23436b3d91a8eecd86deb955d98189a` | 584 B | — | 2026-12-17 15:38:20 | 2026-12-17 15:38:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b7542d1d3f166479…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Dropped Webshell Filename Probe
- Secret/Config File Probe
- Spring Boot Actuator Exposure Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
