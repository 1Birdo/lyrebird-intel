# Sample family `7dff16e1acdde05e`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `7dff16e1acdde05e003bc4b6e1875a41bf6b1d25d60242547d6bda58dd341547` |
| Members | 1 hash(es), 1 archive(s) |
| Type | ELF 32-bit executable (Linux/Unix) |
| Architecture | arm, 32-bit, little-endian, static |
| First seen | 2026-11-17 09:36:34 UTC |
| Last seen | 2026-12-25 12:08:12 UTC |
| Delivering addresses | 1 |
| Delivery | shell appends |
| VirusTotal | not looked up |
| ATT&CK | T1046, T1105 |

## Archive

- [`d44a31fd775f06f1de1fdb3e384df4e31cc3d69ccf45134411d428b5c1cb48e7.zip`](../../d44a31fd775f06f1de1fdb3e384df4e31cc3d69ccf45134411d428b5c1cb48e7.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `d44a31fd775f06f1de1fdb3e384df4e31cc3d69ccf45134411d428b5c1cb48e7` | 856 B | arm | 2026-11-17 09:36:34 | 2026-12-25 12:08:12 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `d44a31fd775f06f1…` shell appends over telnet to `/tmp/.d`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
