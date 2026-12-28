# Sample family `2d11c405b262340c`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `2d11c405b262340c9c1e3c34f3bc7bffbb0f3e2c9ea4ffc3472dc21661b90421` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 64-bit executable (Linux/Unix) |
| Architecture | x86_64, 64-bit, little-endian, static |
| First seen | 2026-12-14 02:25:07 UTC |
| Last seen | 2026-12-18 17:11:34 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1053, T1105, T1496 |

## Archive

- [`3d46c32c22fb7e45d03f5b84bc17a15a930ee6cc1983a23166769cc10de4b277.zip`](../../3d46c32c22fb7e45d03f5b84bc17a15a930ee6cc1983a23166769cc10de4b277.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `3d46c32c22fb7e45d03f5b84bc17a15a930ee6cc1983a23166769cc10de4b277` | 1,048,576 B | x86_64 | 2026-12-14 02:25:07 | 2026-12-18 17:11:34 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `3d46c32c22fb7e45…` shell redirect over ssh to `/var/.c/.s/.u`
  - command: `mkdir -p /var/.c/.s 2>/dev/null; cat > /var/.c/.s/.u`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Cryptominer Deployment
- Download-and-Execute Payload Chain
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
