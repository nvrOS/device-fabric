# Multi-path transport broker

The transport broker is the central differentiator. The user chooses a peer and an object, not a radio or protocol.

## Candidate path families

### Local wired
- Ethernet (including direct link where practical)
- USB data link / USB networking
- future direct high-speed links

### Local wireless
- ordinary Wi‑Fi LAN
- Wi‑Fi Direct / platform peer-to-peer modes
- Apple AWDL when interoperating with AirDrop-capable devices
- Bluetooth LE for discovery/control and Bluetooth transports where useful
- NFC/UWB for proximity, pairing or handoff where APIs permit
- acoustic/ultrasonic signaling as a low-bandwidth discovery/pairing fallback, not a preferred bulk-data channel

### Internet P2P
- direct IPv6
- PCP/NAT-PMP/UPnP mappings where safe and available
- ICE/STUN-style candidate discovery and UDP hole punching
- QUIC or another migration-friendly encrypted data transport
- optional DHT/rendezvous mechanisms for peer discovery
- content-addressed piece transfer inspired by BitTorrent where it improves resume/multi-source behavior

### Relay / store-and-forward
Last resort only. Relays see ciphertext, not object plaintext, and should be avoidable when any direct path works.

## Important correction: DDNS is not NAT traversal

DDNS solves “what public address/name does this endpoint currently have?”. It does **not** by itself make a host behind carrier-grade NAT reachable. CGNAT generally needs IPv6, an explicit mapping if the network permits it, hole punching/ICE, a mesh/VPN-style rendezvous path, or a relay.

## Selection

Maintain per-path measurements:
- time to discover;
- connection setup latency;
- recent success/failure rate;
- RTT/jitter/loss;
- sustained throughput;
- metered/roaming status;
- estimated energy cost;
- foreground/background availability;
- privacy/trust level.

For small clipboard objects, setup latency matters more than peak bandwidth. For large files, the broker can race probes, choose the highest expected completion speed, and migrate if a better path appears.

## Handover

Object identity and chunk verification live above transports. Therefore:
1. transfer starts on path A;
2. verified chunks are committed;
3. path A degrades/disappears;
4. broker establishes path B;
5. only missing chunks continue.

A multi-path implementation may later stripe chunks across several links when doing so is faster and does not waste metered bandwidth.

## Native adapters

Native mechanisms such as AirDrop and Quick Share are treated as path adapters. They may be fastest and most user-friendly when healthy, but the broker must be able to fail around them.

True Universal Clipboard integration may be constrained by private Apple protocols/APIs. We should separate:
- using public clipboard/platform APIs;
- interoperating with/researching Continuity behavior;
- implementing our own reliable clipboard path.

Never promise unsupported private integration before it is experimentally verified.
