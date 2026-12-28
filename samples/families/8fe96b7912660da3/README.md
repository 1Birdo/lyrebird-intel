# Sample family `8fe96b7912660da3`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `8fe96b7912660da33e70cac5dd72838031b3db7464e43c482b57200e7e8a6fc6` |
| Members | 10 hash(es), 1 archive(s) |
| Type | ASCII text, unidentified |
| First seen | 2026-12-14 11:32:57 UTC |
| Last seen | 2026-12-27 21:43:58 UTC |
| Delivering addresses | 10 |
| Delivery | redis SET |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1190 |

## Archive

- [`93a7a797792d489178a106449255cd5ef37da067582d9171475a8cd651b43626.zip`](../../93a7a797792d489178a106449255cd5ef37da067582d9171475a8cd651b43626.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `3486effc960acb21bff812e7c31c49e0fdc825c442de43693dacd73286305cc5` | 304 B | — | 2026-12-14 11:32:57 | 2026-12-14 11:32:57 | variant of `93a7a797792d4891…` | — |
| `1c4e99608609b5d66ba1920c4623529d567fda5f326a4f145c3d33dbe5105f6c` | 286 B | — | 2026-12-14 21:57:59 | 2026-12-14 21:57:59 | variant of `93a7a797792d4891…` | — |
| `f4f81e8863b2a8c3b49f385768110d13dfb9d4918c0620181526bb9f2d0834d7` | 969 B | — | 2026-12-15 09:44:51 | 2026-12-15 09:44:51 | variant of `93a7a797792d4891…` | — |
| `0e884681a58e03d307f07c38206fe491cc393df81f0608be6ca8ecb35e7a539f` | 1,001 B | — | 2026-12-15 23:54:48 | 2026-12-15 23:54:48 | variant of `93a7a797792d4891…` | — |
| `7d4a124ed2a98dbc8c614b4fed5e5ec5d918dbc34d83fa11cd3482aa4e2c60bd` | 1,008 B | — | 2026-12-18 02:54:05 | 2026-12-18 02:54:05 | variant of `93a7a797792d4891…` | — |
| `c124b9215eb1a47de6174521c99c834ccf284de75210d995bde9a35a118c8bc7` | 1,016 B | — | 2026-12-18 06:31:30 | 2026-12-18 06:31:30 | variant of `93a7a797792d4891…` | — |
| `b863c61acafb88080a6a16d7650ec3da0b2418caf35f33925a5fb6dcd6456887` | 985 B | — | 2026-12-18 11:22:11 | 2026-12-18 11:22:11 | variant of `93a7a797792d4891…` | — |
| `d9d6b7eba89bdd2f500b3b9d529a38a471ddaaa41798877f9ac6757e900103e2` | 1,002 B | — | 2026-12-22 05:10:08 | 2026-12-22 05:10:08 | variant of `93a7a797792d4891…` | — |
| `7d417cca5df677bd5edb72ad73def72b201722c4b4726a3218f0145be55e9a7f` | 978 B | — | 2026-12-25 05:23:44 | 2026-12-25 05:23:44 | variant of `93a7a797792d4891…` | — |
| `93a7a797792d489178a106449255cd5ef37da067582d9171475a8cd651b43626` | 1,028 B | — | 2026-12-27 21:43:58 | 2026-12-27 21:43:58 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `3486effc960acb21…` redis SET over redis
- `1c4e99608609b5d6…` redis SET over redis
- `f4f81e8863b2a8c3…` redis SET over redis
- `0e884681a58e03d3…` redis SET over redis
- `7d4a124ed2a98dbc…` redis SET over redis
- `c124b9215eb1a47d…` redis SET over redis
- `b863c61acafb8808…` redis SET over redis
- `d9d6b7eba89bdd2f…` redis SET over redis
- `7d417cca5df677bd…` redis SET over redis
- `93a7a797792d4891…` redis SET over redis

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Redis Cron / authorized_keys Persistence
- Redis Unauthenticated RCE Kill Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
