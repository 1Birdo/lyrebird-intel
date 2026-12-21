# Sample family `851a07504ab520ba`

> **Warning: live malware.** These are live malware samples, captured inert. Each archive is a ZIP encrypted with the password `infected` — the convention for distributing malware, so nothing unpacks by accident and antivirus does not quarantine a clone. It is not secrecy. Handle only in an isolated analysis environment, and never execute anything here.

| | |
|---|---|
| Family key | `851a07504ab520bacde0e9bfb5c3c205e7950cf3fa5204b9cc6ca3d6bef34f00` |
| Members | 1 hash(es), 1 archive(s) |
| Type | script (#!/bin/sh) |
| Interpreter | sh |
| First seen | 2026-12-12 02:25:38 UTC |
| Last seen | 2026-12-12 02:25:38 UTC |
| Delivering addresses | 1 |
| Delivery | shell redirect |
| VirusTotal | not looked up |
| ATT&CK | T1105 |

## Archive

- [`a674ae2c3e74945f047be0884ef0ab4ff52a530746bfed9b0637a0eaf603cada.zip`](../../a674ae2c3e74945f047be0884ef0ab4ff52a530746bfed9b0637a0eaf603cada.zip) -- ZIP, password `infected`.

## Members

| sha256 | size | arch | first seen | last seen | archive | VirusTotal |
|---|---|---|---|---|---|---|
| `a674ae2c3e74945f047be0884ef0ab4ff52a530746bfed9b0637a0eaf603cada` | 1,669 B | sh | 2026-12-12 02:25:38 | 2026-12-12 02:25:38 | published | — |

Hashes of each member: md5 and sha1 are in [`INDEX.csv`](../../INDEX.csv).

## How it arrived

Attacker input, verbatim: hostile by definition, never to be run. URLs are defanged here and intact in the CSV.

- `a674ae2c3e74945f…` shell redirect over ssh to `/var/tmp/deploy.sh`
  - command: `md5sum /var/tmp/deploy.sh \| cut -c1-32`

---

Part of the [samples index](../../README.md). Captured by a Lyrebird honeypot; services are emulated and nothing here was ever run.
