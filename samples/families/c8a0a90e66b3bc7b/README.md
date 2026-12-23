# Sample family `c8a0a90e66b3bc7b`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c8a0a90e66b3bc7bc365091cce0b34d931d2c80df8997fca365e23574b8b048b` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | x86, 32-bit, little-endian, static |
| First seen | 2026-09-24 09:33:17 UTC |
| Last seen | 2026-12-23 03:18:50 UTC |
| Delivering addresses | 12 |
| Delivery | shell redirect |
| VirusTotal | 0/75 engines |
| ATT&CK | T1105 |

## Archive

- [`f74a8b06db4f8f48f4a19ea5c01bade2a0dfb9290c4ed04a3f1a3eaa298a843d.zip`](../../f74a8b06db4f8f48f4a19ea5c01bade2a0dfb9290c4ed04a3f1a3eaa298a843d.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `f74a8b06db4f8f48f4a19ea5c01bade2a0dfb9290c4ed04a3f1a3eaa298a843d` | 348 B | x86 | 2026-09-24 09:33:17 | 2026-12-23 03:18:50 | published | 0/75 |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `f74a8b06db4f8f48…` shell redirect over ssh to `/bin/svk03gls9bkrgthyrzr3xjutql`
  - command: `LC_ALL=C rm -f /bin/cpjg7018rl5o7t9hp8wul8pmtg`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
