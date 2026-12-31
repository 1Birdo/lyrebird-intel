# Sample family `8f88f22fba7a06ea`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `8f88f22fba7a06ea2cbad67d6b5c001577ada88a6dc2a082d4e0d1762eea8189` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | arm, 32-bit, little-endian, static |
| First seen | 2026-12-30 22:42:34 UTC |
| Last seen | 2026-12-30 22:42:34 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1105 |

## Archive

- [`93840e0e7a852fdc7eafef62bb7c1ff8ce6f54318eeadc5bc29051d970ea28d3.zip`](../../93840e0e7a852fdc7eafef62bb7c1ff8ce6f54318eeadc5bc29051d970ea28d3.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `93840e0e7a852fdc7eafef62bb7c1ff8ce6f54318eeadc5bc29051d970ea28d3` | 1,048,576 B | arm | 2026-12-30 22:42:34 | 2026-12-30 22:42:34 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `93840e0e7a852fdc…` shell redirect over ssh to `/sbin/apcid`
  - command: `scp -t /sbin/apcid`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
