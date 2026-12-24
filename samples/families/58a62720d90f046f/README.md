# Sample family `58a62720d90f046f`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `58a62720d90f046fa8563bb97f85abe4981f037aaf244a1d75410f9ea175f0df` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-22 04:04:04 UTC |
| Last seen | 2026-12-22 04:04:04 UTC |
| Delivering addresses | 1 |
| Delivery | adb push |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1053, T1059, T1105, T1190, T1595 |

## Archive

- [`67f151d92766b47dd34c4e563fed9b560d1ccdc4315377df147b576d6e57cf42.zip`](../../67f151d92766b47dd34c4e563fed9b560d1ccdc4315377df147b576d6e57cf42.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `67f151d92766b47dd34c4e563fed9b560d1ccdc4315377df147b576d6e57cf42` | 30 B | — | 2026-12-22 04:04:04 | 2026-12-22 04:04:04 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `67f151d92766b47d…` adb push over adb

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- AVTECH IP Camera CloudSetup.cgi Command Execution
- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- IoT/CPE Firmware Endpoint Probe
- JAWS Webserver / MVPower DVR Unauthenticated Shell
- Netgear DGN CGI Command Injection
- OS Command Injection
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
