# Sample family `ccae37c712ae6e23`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `ccae37c712ae6e235f76e8efa8e66f5fe614b93c74e74e29cb074f5bc42b6831` |
| Members | 2 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | arm, 32-bit, little-endian, static |
| First seen | 2026-12-13 17:02:35 UTC |
| Last seen | 2026-12-13 17:04:33 UTC |
| Delivering addresses | 2 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`3938bbc8f295620a4af18c31749f61545fdb70a03d0f7748d2275b8b5326fefc.zip`](../../3938bbc8f295620a4af18c31749f61545fdb70a03d0f7748d2275b8b5326fefc.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `3938bbc8f295620a4af18c31749f61545fdb70a03d0f7748d2275b8b5326fefc` | 136,676 B | arm | 2026-12-13 17:02:35 | 2026-12-13 17:03:53 | published | — |
| `d844abcf0aeac0ca9bf79e8a504ea97f22d9c2e4c010e2da6a46a4c2743c5bb9` | 136,668 B | arm | 2026-12-13 17:04:33 | 2026-12-13 17:04:33 | variant of `3938bbc8f295620a…` | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `3938bbc8f295620a…` shell appends over telnet to `/var/.h`
- `d844abcf0aeac0ca…` shell appends over telnet to `/var/.h`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
