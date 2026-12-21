# Sample family `8f9367407da91286`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `8f9367407da91286a4c493cdea72fc9266b7fe9270dde2cd63768225e9505b4e` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-17 02:11:02 UTC |
| Last seen | 2026-12-17 02:11:02 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`cb5727b68351fdd28e820c81f17bd9f8ba3d3add62d7fbe2d760f76a2cd11488.zip`](../../cb5727b68351fdd28e820c81f17bd9f8ba3d3add62d7fbe2d760f76a2cd11488.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `cb5727b68351fdd28e820c81f17bd9f8ba3d3add62d7fbe2d760f76a2cd11488` | 1,122 B | — | 2026-12-17 02:11:02 | 2026-12-17 02:11:02 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `cb5727b68351fdd2…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent
- Dropped Webshell Filename Probe
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
