# Sample family `c054ab3ce6360265`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c054ab3ce63602656d72366e075c74aef53645b24d30056a64a51443dcf2ae2e` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2027-01-01 11:15:27 UTC |
| Last seen | 2027-01-01 11:15:27 UTC |
| Delivering addresses | 1 |
| Delivery | redis LPUSH |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`c0d32b5b38f9dad809de2105df8e2fdeef9df4357cfbe85e355f94197b05477a.zip`](../../c0d32b5b38f9dad809de2105df8e2fdeef9df4357cfbe85e355f94197b05477a.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `c0d32b5b38f9dad809de2105df8e2fdeef9df4357cfbe85e355f94197b05477a` | 108 B | — | 2027-01-01 11:15:27 | 2027-01-01 11:15:27 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `c0d32b5b38f9dad8…` redis LPUSH over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
