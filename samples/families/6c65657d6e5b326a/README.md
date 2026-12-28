# Sample family `6c65657d6e5b326a`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `6c65657d6e5b326a00ee8eaadd2e16122eda71658dae8051247da76a576cb9c0` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-18 05:09:24 UTC |
| Last seen | 2026-12-18 17:11:04 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1496 |

## Archive

- [`1b32237e16c5832313a0bde570d622f8f95030f20990d3804f598eb4391f40fc.zip`](../../1b32237e16c5832313a0bde570d622f8f95030f20990d3804f598eb4391f40fc.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `1b32237e16c5832313a0bde570d622f8f95030f20990d3804f598eb4391f40fc` | 393,215 B | x86_64 | 2026-12-18 05:09:24 | 2026-12-18 17:11:04 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `1b32237e16c58323…` shell redirect over ssh to `/var/.c/.s/.u`
  - command: `mkdir -p /var/.c/.s 2>/dev/null; cat > /var/.c/.s/.u`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Cryptominer Deployment
- Download-and-Execute Payload Chain
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
