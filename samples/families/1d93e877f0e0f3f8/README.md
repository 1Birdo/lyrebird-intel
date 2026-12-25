# Sample family `1d93e877f0e0f3f8`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `1d93e877f0e0f3f81a17f52b237a6480b22fb5dfb1be59f487ce004849e1a511` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-24 23:42:41 UTC |
| Last seen | 2026-12-24 23:42:41 UTC |
| Delivering addresses | 1 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`47ef8f3266fda48fdd9c346aa438ecb52583deef5cabdddaf52e675eef0254d9.zip`](../../47ef8f3266fda48fdd9c346aa438ecb52583deef5cabdddaf52e675eef0254d9.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `47ef8f3266fda48fdd9c346aa438ecb52583deef5cabdddaf52e675eef0254d9` | 404 B | — | 2026-12-24 23:42:41 | 2026-12-24 23:42:41 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `47ef8f3266fda48f…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
