# Sample family `735ec9351a318579`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `735ec9351a3185792e27d99db29ece87a48cf2b1f65f6c93f4d3386025fc0327` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-15 17:22:39 UTC |
| Last seen | 2026-12-15 17:22:39 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`3fa97f06be3231a1f92db7d40fdaf487c79d515f48c3c14a3a3bf204ea6bff7e.zip`](../../3fa97f06be3231a1f92db7d40fdaf487c79d515f48c3c14a3a3bf204ea6bff7e.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `3fa97f06be3231a1f92db7d40fdaf487c79d515f48c3c14a3a3bf204ea6bff7e` | 236 B | — | 2026-12-15 17:22:39 | 2026-12-15 17:22:39 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `3fa97f06be3231a1…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
