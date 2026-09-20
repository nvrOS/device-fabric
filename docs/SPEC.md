# Device Fabric — seed specification

## Scope

Device Fabric is a secure multi-path substrate for exchanging transient and durable user objects across a person's devices. A transfer is defined independently of the transport carrying it.

### Initial objects
- multi-format clipboard payloads;
- text, URLs and images;
- files and directory manifests;
- small structured objects (JSON/CBOR or successor);
- lazy references to large content.

The object model must remain extensible enough for a future OS to add tabs, contacts, app intents, notifications, sessions and other native objects without changing the trust model.

## Identity and trust

Each installation/device owns a long-lived identity keypair. Pairing creates an explicit trusted-peer relationship. Cloud identity may assist discovery/recovery later, but must not become a plaintext relay or sole root of trust.

Required: mutual authentication, revocation, human-verifiable QR/code pairing, platform keystore use, session forward secrecy where feasible, capability/version negotiation, and per-peer policy.

## Multi-path behavior

The broker discovers all viable paths, scores them, may race connection setup, and can migrate a resumable transfer when conditions change. Selection must consider setup latency, throughput, loss, cost/metering, energy, privacy, device state and recent reliability.

Native ecosystem transports are adapters, not privileged assumptions: AirDrop/AWDL, Quick Share and platform-native clipboard continuity should be used where technically and legally available. The open Device Fabric protocol is another path, not necessarily the first path.

See [TRANSPORTS.md](TRANSPORTS.md).

## Clipboard

Clipboard synchronization is event-driven, content-ID deduplicated, and policy-controlled. Modes include manual send, automatic text sync, MIME allowlists, size thresholds, sensitive-content exclusions and per-device rules.

Named registers remain first-class:
`echo token | df copy --register ssh`
`df paste --register ssh`

History is optional, local by default, and encrypted if persisted. Platform-native clipboard continuity can be observed/used as one adapter where APIs permit it; Device Fabric must still work when that mechanism is offline or broken.

## File transfer

A transfer is a manifest plus verified chunks. It should stream immediately, resume after interruption, preserve portable metadata, verify integrity, support directories, and migrate transports without invalidating progress.

The receiver may choose a destination, an OS-native inbox, or a shared shelf. BitTorrent-like piece hashing/swarming ideas may be reused, but trusted two-device transfer does not need to literally be BitTorrent.

## iOS/iPadOS

Initial integration: Share Extension, App/Shortcut intents, notifications, Files integration where useful, and native interop research. The design must assume iOS can suspend the application and therefore cannot depend on an immortal background daemon.

## Android

Priority research/support order:
1. Pixel/reference Android and Google Quick Share.
2. Xiaomi/HyperOS.
3. Samsung.
4. OPPO/OnePlus/Vivo/Honor/Motorola/Transsion based on current Quick Share/AirDrop interoperability and market relevance.

Adapters should exploit system share sheets, Quick Share capabilities and nearby APIs where public access permits them, while retaining the open fallback protocol.

## Linux

Wayland and headless Linux are first-class. Provide a lightweight user daemon, CLI-only operation, clipboard adapters, file-manager integration where available, and enough diagnostics to see exactly which discovery/transport route was selected.

## Future OS boundary

Keep stable boundaries between identity/trust, discovery, link probing, transport broker, session protocol, content store, clipboard semantics, platform adapters and UI. No Apple/Google/Microsoft identity or wire protocol may be foundational.

## Success criteria

- Clipboard round-trip on a healthy LAN feels instantaneous and targets <100 ms broker overhead.
- A transfer can change from Wi‑Fi to Ethernet/USB/Internet path and continue from verified chunks.
- Failure of AirDrop/Quick Share/native continuity does not imply failure of the user action.
- 1 GB interrupted transfer resumes rather than restarts.
- Headless Linux works entirely via CLI.
- Diagnostics can explain path selection and every failed candidate.
- A future OS can implement the protocol without importing today's app architecture.
