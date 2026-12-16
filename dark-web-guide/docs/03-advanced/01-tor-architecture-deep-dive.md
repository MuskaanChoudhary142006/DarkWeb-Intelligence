# 1. Tor Architecture Deep Dive

## Directory Authorities and Consensus
A small set of trusted **directory authorities** vote hourly to produce a **consensus document** listing all known relays, their flags (Guard, Exit, Stable, Fast), and bandwidth weights. Clients download it to pick relays.

## Path Selection
- Guard nodes are chosen once and kept for long periods to reduce the chance an attacker's relay is repeatedly picked as the entry
- Selection is **bandwidth-weighted**
- Relays in the same family or network range are avoided in a single circuit

## Cells and Encryption
- Traffic is divided into fixed-size **cells** (512 bytes in the classic format) to resist simple size-based analysis
- Circuit keys are negotiated with the **ntor** handshake (Curve25519-based)
- Each hop adds or removes a layer of symmetric encryption (AES-CTR for relay cells)

## Pluggable Transports
Tools that disguise Tor traffic where it is blocked:
- **obfs4:** obfuscates traffic to look random
- **Snowflake:** uses short-lived WebRTC proxies run by volunteers
- **meek:** routes through CDNs (domain fronting style)
- **Bridges:** unlisted entry relays

## Onion Service v3 Internals
- Identity is an ed25519 key; the `.onion` address encodes the public key, checksum, and version
- **Blinded keys** produce per-time-period descriptor IDs, limiting directory enumeration
- **Client authorization** allows restricted services
- Optional protections include **proof-of-work** puzzles against denial-of-service

## Congestion and Performance
Ongoing work on congestion control, relay bandwidth scanning, and conflux (traffic splitting) to improve speed.

## Design Philosophy
Tor is a **low-latency** system. This makes it usable for browsing, but it also means it cannot fully defend against an adversary who can observe both ends of a connection.
