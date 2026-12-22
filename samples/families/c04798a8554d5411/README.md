# Sample family `c04798a8554d5411`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `c04798a8554d54113983f0f7422befb2a2d38a4fa875af3e197a170e28767d54` |
| Members | 1 hash(es), 1 archive(s) |
| Type | script (#!/usr/bin/env bash) |
| Interpreter | bash |
| First seen | 2026-11-25 22:44:16 UTC |
| Last seen | 2026-12-18 21:24:27 UTC |
| Delivering addresses | 18 |
| Delivery | shell redirect |
| VirusTotal | 0/76 engines |
| ATT&CK | T1046, T1053, T1105 |

## Archive

- [`bc36e729c6463e7120677c0d59b9d793401b320520201043048577d4d94cee28.zip`](../../bc36e729c6463e7120677c0d59b9d793401b320520201043048577d4d94cee28.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `bc36e729c6463e7120677c0d59b9d793401b320520201043048577d4d94cee28` | 1,421 B | bash | 2026-11-25 22:44:16 | 2026-12-18 21:24:27 | published | 0/76 |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `bc36e729c6463e71…` shell redirect over ssh to `/tmp/w.sh`
  - command: `CRON="$(crontab -l 2>/dev/null \|\| true)" echo "$CRON" \| grep -F '/tmp/w.sh "astats" "netai" "kstats" "ssh 1 az"' >/dev/null 2>&1 \|\| \   printf '%s\n%s\n' "@reboot  /tmp/w.sh "asta…`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain
- Host Reconnaissance Commands
- Persistence Mechanism

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
