# Device Fabric

**Working title.** In networking, a *fabric* is the interconnect that hides individual links behind one connectivity layer. That is exactly the intended role here: devices exchange clipboard data, files, links and future OS objects without the user needing to care whether the actual path is AirDrop/AWDL, Quick Share, Wi‑Fi, Ethernet, USB, Bluetooth, Internet P2P or a relay.

This is not intended to become “yet another AirDrop clone”. It is an **interoperability and transport broker** that should make existing ecosystem mechanisms more reliable where possible, bridge between ecosystems, and provide an open fallback protocol when proprietary paths fail.

## Product goal

Make “copy there / paste here” and “send this file to that device” boringly reliable across:

- iPhone / iPad / macOS, including AirDrop and Universal Clipboard integration/research;
- Android, initially Pixel and Xiaomi, then Samsung/OPPO/OnePlus/Vivo/Honor/Motorola/Transsion;
- Linux desktops and headless machines;
- future custom desktop/mobile operating systems.

The project also exists as a research vehicle: document why cross-device exchange still fails in 2026, what each ecosystem actually does on the wire, and which failure modes can be routed around automatically.

## Core UX

- One logical clipboard across trusted devices, with explicit policy and history.
- Send a file/directory/image/URL without selecting a transport.
- Race or switch transports automatically and keep the fastest healthy path.
- Resume an interrupted transfer over a different path without starting over.
- Reuse native AirDrop / Quick Share / platform clipboard paths when they are available and better.
- Fall back through direct P2P paths before using an encrypted relay.
- CLI primitives for terminal-first workflows: `df copy`, `df paste`, `df send`, `df receive`.
- iOS Share Extension / Shortcuts integration where background restrictions prevent a persistent daemon.
- No mandatory central cloud account.

## Principles

1. Reliability before ecosystem purity.
2. Local-first and offline-capable.
3. End-to-end encrypted between trusted devices.
4. Multi-path: discovery, transport and object semantics are separate layers.
5. Opportunistic interoperability with native mechanisms; never depend on only one.
6. Content-addressed/chunked transfers so failover can continue in-place.
7. Protocol-first and future-OS friendly.
8. Measure every path: latency, bandwidth, setup time, energy, loss and recent success rate.
9. A server is a last-resort rendezvous/relay, not the default data path.
10. Fail visibly only after the broker has exhausted viable paths.

## Status

Specification/research seed; implementation choices are intentionally not frozen.

See:
- [Seed specification](docs/SPEC.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Transport broker](docs/TRANSPORTS.md)
- [Interop research](docs/INTEROP.md)
