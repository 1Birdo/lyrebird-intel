# Sample family `81c7785279c7f3d1`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `81c7785279c7f3d16e5a2576e2e1488c515630caa2eb54e33a35bdb28a29e810` |
| Members | 1 hash(es), 1 archive(s) |
| Type | script (#!/bin/bash) |
| Interpreter | bash |
| First seen | 2026-12-18 10:32:53 UTC |
| Last seen | 2026-12-20 02:10:51 UTC |
| Delivering addresses | 2 |
| Delivery | shell redirect |
| VirusTotal | 40/74 engines, `trojan.ircbot/shell` |
| ATT&CK | T1105 |

## Archive

- [`6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b.zip`](../../6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `6d1fe6ab3cd04ca5d1ab790339ee2b6577553bc042af3b7587ece0c195267c9b` | 4,745 B | bash | 2026-12-18 10:32:53 | 2026-12-20 02:10:51 | published | 40/74 |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `6d1fe6ab3cd04ca5…` shell redirect over ssh to `/tmp/p8Cz8CwB`
  - command: `scp -t /tmp/PKq7Ojdk`

## Detections on the delivering sessions

These fired for the sessions that delivered the file, not for the file itself.

- Download-and-Execute Payload Chain

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
