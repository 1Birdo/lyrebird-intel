# Sample family `00918659cc639b94`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `00918659cc639b94fd679794974729242bac624c240c1087327552fb0b0cb748` |
| Members | 1 hash(es), 1 archive(s) |
| Type | unknown binary |
| First seen | 2026-12-29 12:06:04 UTC |
| Last seen | 2026-12-29 12:13:10 UTC |
| Delivering addresses | 1 |
| Delivery | adb push |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1190 |

## Archive

- [`df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119.zip`](../../df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `df3f619804a92fdb4057192dc43dd748ea778adc52bc498ce80524c014b81119` | 4 B | — | 2026-12-29 12:06:04 | 2026-12-29 12:13:10 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `df3f619804a92fdb…` adb push over adb

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
