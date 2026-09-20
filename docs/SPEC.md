# Device Fabric — seed specification

## 1. Scope

Device Fabric is a secure peer-to-peer substrate for exchanging transient and durable user objects across a person's devices.

### v0 object types

- `text/plain`
- URLs
- images
- one or more files
- directory manifests
- clipboard payloads with multiple MIME representations
- small structured JSON/CBOR objects
- references to objects too large to eagerly transfer

The protocol must remain extensible so a future OS can add contacts, app intents, tabs, sessions, notifications or other native objects without changing the trust model.

## 2. Device identity and trust

Each installation creates a long-lived device identity keypair. Pairing is explicit and produces a trusted peer relationship. A user account may be added later for discovery/recovery but must not become a plaintext relay or root of trust.

Requirements:
- mutual authentication;
- forward-secure encrypted sessions where feasible;
- per-device revocation;
- human-verifiable pairing code / QR flow;
- keys stored in the strongest platform keystore available;
- protocol version and capability negotiation.

## 3. Discovery and transport

Preferred order:
1. Local discovery with mDNS/DNS-SD or equivalent.
2. Direct IP connection on trusted LAN.
3. NAT-friendly encrypted overlay or WireGuard-class transport for remote peers.
4. Optional relay only when direct connectivity is impossible; relay must not see plaintext.

Transport is deliberately separable from the object protocol.

## 4. Clipboard

Clipboard synchronization is event-driven and deduplicated by object/content ID.

Policy must be configurable:
- manual send only;
- auto-sync text;
- auto-sync selected MIME classes;
- per-device allow/deny;
- size thresholds;
- sensitive-content exclusions.

Named registers are first-class. Example:
`echo token | df copy --register ssh`
`df paste --register ssh`

Clipboard history is optional, local by default, encrypted at rest if persisted.

## 5. File transfer

A transfer is a manifest plus content chunks.

Desired properties:
- streaming before the full object is buffered;
- resumable transfers;
- integrity hashes;
- deduplication/content addressing where beneficial;
- directory trees;
- metadata preservation where portable;
- explicit conflict policy;
- receiver can choose destination or expose an OS-native inbox.

Large objects may be represented by references and fetched lazily.

## 6. Shared shelf

The shelf is an encrypted, small cross-device inbox/history. It is not intended to become a general cloud drive.

Entries contain:
- object ID;
- type and MIME variants;
- sender;
- creation/expiry timestamps;
- optional human label/register;
- preview metadata;
- availability state and origin peer.

Retention policies should include ephemeral, N-items, N-hours/days and pinned.

## 7. iOS/iPadOS integration

Initial integration should use:
- Share Extension for sending text, URLs, images and files;
- Action/Shortcut intents for explicit copy/paste/send/receive actions;
- Files integration later if it can be implemented without turning Device Fabric into a cloud-drive clone;
- notifications for incoming transfers where useful.

The design must not rely on an iOS app remaining continuously alive in the background.

## 8. Linux integration

First-class targets:
- Wayland desktops;
- terminal-only/headless hosts;
- systemd user service or similarly lightweight daemon;
- clipboard adapters for wl-clipboard/data-control protocols where supported;
- file-manager share target where desktop integration allows it.

CLI and daemon must work without a GUI.

## 9. Future OS boundary

The core should eventually be usable below the app layer as an OS service.

Keep stable separations between:
- identity/trust;
- discovery;
- transport;
- object store;
- clipboard semantics;
- transfer/session protocol;
- platform adapters;
- UI.

Avoid encoding Apple, Android, Linux or any particular desktop environment into the wire protocol.

## 10. Non-goals for v0

- general-purpose cloud storage;
- chat/messaging;
- device backup;
- collaborative document editing;
- mandatory centralized account service;
- remote desktop.

## 11. Success criteria for first prototype

- Linux ↔ Linux text round-trip under ~100 ms on a normal LAN excluding user interaction.
- Linux ↔ iPhone explicit share in a few taps.
- 1 GB interrupted file transfer resumes without restarting from zero.
- Peer cannot read data after revocation and session/key expiry.
- Headless Linux node works entirely from CLI.
