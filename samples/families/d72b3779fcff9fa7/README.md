# Sample family `d72b3779fcff9fa7`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `d72b3779fcff9fa7dbdd06314092064134d1298b21c2d46110b59dd0b63bfdfc` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-09 18:58:19 UTC |
| Last seen | 2026-12-09 18:58:19 UTC |
| Delivering addresses | 1 |
| Delivery | http request body |
| VirusTotal | not looked up |
| ATT&CK | T1105, T1595 |

## Archive

- [`b4087ae1500e42879399775d050e9ce0fbfbb633247b891a5fa5c880ebc416f1.zip`](../../b4087ae1500e42879399775d050e9ce0fbfbb633247b891a5fa5c880ebc416f1.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `b4087ae1500e42879399775d050e9ce0fbfbb633247b891a5fa5c880ebc416f1` | 996 B | — | 2026-12-09 18:58:19 | 2026-12-09 18:58:19 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `b4087ae1500e4287…` http request body over http

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Automated Scanner User-Agent
- Dropped Webshell Filename Probe
- Secret/Config File Probe

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
