# Sample family `bfa2de1fbef05972`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `bfa2de1fbef05972a5f5c887b7af0ca4b19f9884a54d557f2be4d59a86ebac51` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-18 17:11:20 UTC |
| Last seen | 2026-12-18 17:11:20 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1496 |

## Archive

- [`d0c504191cdf4fcbcde7d4afb9ca887520da519d99fc9e7ca3cebf4a53085d7f.zip`](../../d0c504191cdf4fcbcde7d4afb9ca887520da519d99fc9e7ca3cebf4a53085d7f.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d0c504191cdf4fcbcde7d4afb9ca887520da519d99fc9e7ca3cebf4a53085d7f` | 491,519 B | x86_64 | 2026-12-18 17:11:20 | 2026-12-18 17:11:20 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d0c504191cdf4fcb…` shell redirect over ssh to `/var/.c/.s/.u`
  - command: `mkdir -p /var/.c/.s 2>/dev/null; cat > /var/.c/.s/.u`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Cryptominer Deployment
- Download-and-Execute Payload Chain
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
