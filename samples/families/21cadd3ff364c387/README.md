# Sample family `21cadd3ff364c387`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `21cadd3ff364c387c8e360e986cf81546ad4b341852bf0b1bfad2bad99260bfb` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-09-26 22:54:35 UTC |
| Last seen | 2026-12-21 08:12:05 UTC |
| Delivering addresses | 11 |
| Delivery | shell redirect |
| VirusTotal | 0/74 engines |
| ATT&CK | T1105 |

## Archive

- [`e374a7ad447d2cf791ecae122894a51ba723901ea132e7fa16cd47c44e4a1769.zip`](../../e374a7ad447d2cf791ecae122894a51ba723901ea132e7fa16cd47c44e4a1769.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `e374a7ad447d2cf791ecae122894a51ba723901ea132e7fa16cd47c44e4a1769` | 512 B | x86_64 | 2026-09-26 22:54:35 | 2026-12-21 08:12:05 | published | 0/74 |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `e374a7ad447d2cf7…` shell redirect over ssh to `/bin/3ijzbxcy95jnan6w80sbwen178`
  - command: `LC_ALL=C rm -f /bin/cpjg7018rl5o7t9hp8wul8pmtg`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
