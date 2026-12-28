# Sample family `b799abbdfc97a146`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `b799abbdfc97a1468cfa9e73646458e9b1ccffe9e88c6cc0e391135df4ed94ac` |
| Members | 1 hash(es), 1 archive(s) |
| Type | PHP source (likely webshell) |
| First seen | 2026-12-23 04:26:30 UTC |
| Last seen | 2026-12-23 04:26:33 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`d50a81fb392ddd2e520b08856fb4e07e9feae81fe12c7971d48bd9f32a8898f8.zip`](../../d50a81fb392ddd2e520b08856fb4e07e9feae81fe12c7971d48bd9f32a8898f8.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d50a81fb392ddd2e520b08856fb4e07e9feae81fe12c7971d48bd9f32a8898f8` | 647 B | — | 2026-12-23 04:26:30 | 2026-12-23 04:26:33 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d50a81fb392ddd2e…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
