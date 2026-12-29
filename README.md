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

## Reference product: Continoid

[Continoid](https://github.com/continoid/continoid) is a useful existing continuity product for Android and macOS. Its documented features provide a concrete UX and transport benchmark for Fabric, rather than a replacement for Fabric's broader platform and protocol goals.

| Capability | Continoid (documented) | Device Fabric (target, not implemented yet) |
| --- | --- | --- |
| Platforms | Android 8+ and macOS 13+ | Android, iOS/iPadOS, macOS, Linux (desktop/headless), future OS |
| Clipboard | Both directions; Android background sending may require a user action | Multi-peer, bidirectional, policy-controlled clipboard with manual fallback when OS restrictions apply |
| Files and links | Two-way file/folder delivery, retry/resume, Mac-side browsing of granted phone storage, browser handoff | Push and pull in either direction, scoped browsing, resumable content-addressed transfers across transports, share-sheet and CLI support |
| Notifications and phone services | Android notifications, SMS, calls and codes available on Mac; notification actions/dismissals can flow back | Optional notification publishing/consumption in both directions; role-based calls/messages/codes where the provider and OS allow it |
| Remote interaction | Phone-to-Mac input, interactive screen sharing in both directions, tablet as extended Mac display | Research equivalent two-way screen sharing, remote input and extended display across supported peers, with separate explicit consent |
| Connectivity | Wi-Fi, USB with Wi-Fi failover, Tailscale, optional self-hosted encrypted relay | Transport broker across native and open paths (including LAN, Ethernet, USB, Bluetooth, Internet P2P and relay); scored selection and resumable migration |
| Trust | Account-free pairing and feature permissions | Mutual peer authentication, independently revocable per-feature/per-direction grants, local-first operation |

**Bidirectional by design:** no permanent phone/client or desktop/server role. Any trusted peer should be able to originate and receive clipboard, files, links and other supported objects. For interactive features, either peer may request a session and the other may grant it, subject to OS support and consent. Notifications from desktop to phone matter as much as phone to desktop; the same applies to sending versus retrieving files and to remote input in the reverse direction. Capability negotiation must make asymmetric OS limitations explicit rather than silently dropping the reverse flow. Sensitive data stays excluded by default, and state synchronization must prevent feedback loops and duplicates.

Continoid demonstrates practical solutions to Android clipboard restrictions and USB/Wi-Fi transitions. The comparison is based on its [user guide](https://github.com/continoid/continoid/blob/main/docs/user-guide.md) and [compatibility notes](https://github.com/continoid/continoid/blob/main/docs/compatibility.md), not our own device benchmarks. Its code is licensed AGPL-3.0-only; assess compatibility before any reuse.

Follow-up: [#1 — Evaluate Continoid and design bidirectional cross-device continuity](https://github.com/nvrOS/device-fabric/issues/1).

## Other continuity projects and reusable components

| Existing project | What it already solves | What Fabric should reuse or learn |
| --- | --- | --- |
| [KDE Connect](https://github.com/KDE/kdeconnect-kde) | Two-way clipboard, file/link sharing, Android notifications/SMS, media and input controls, plugin-based architecture; Linux/Android plus Apple clients | **Integrate the existing daemon via D-Bus/CLI first.** Verify capability and direction parity, especially on iOS. Compare its plugin and link-provider model to ours. |
| [GSConnect](https://github.com/GSConnect/gnome-shell-extension-gsconnect) / [Valent](https://github.com/andyholmes/valent) | KDE Connect-compatible GNOME integration | Reuse local integration/peer clients and study Wayland behavior, rather than maintain another GNOME service. |
| [LocalSend](https://github.com/localsend/localsend) | Cross-platform LAN file/text transfer, including iOS and Android; documented reverse download flow | **Evaluate its existing [Rust core](https://github.com/localsend/localsend/tree/main/packages/core) and [CLI](https://github.com/localsend/localsend/tree/main/cli)** for a compatibility adapter. |
| [Iroh](https://github.com/n0-computer/iroh) + [iroh-blobs](https://github.com/n0-computer/iroh-blobs) | Key-addressed QUIC connections, direct/relay fallback, verified content-addressed range transfer | **First candidate for Fabric's own portable data plane.** Pin a tested release; upstream blobs maturity and mobile/link-switch behavior require validation. |
| [Syncthing](https://github.com/syncthing/syncthing) | Continuous folder sync, blocks, versioning and conflicts | Optional existing daemon/API for explicitly shared durable folders, not transient clipboard. |
| [Tailscale](https://github.com/tailscale/tailscale) / [Headscale](https://github.com/juanfont/headscale) | Private overlay connectivity | Reuse an existing trusted overlay as one IP path; no mandatory VPN. |
| [PairDrop](https://github.com/schlagmichdoch/PairDrop) / [Magic Wormhole](https://github.com/magic-wormhole/magic-wormhole) | Browser sharing or one-time code-based transfer | Guest transfer fallback without enrolling a permanent peer. |
| [NearDrop](https://github.com/grishka/NearDrop), [RQuickShare](https://github.com/Martichou/rquickshare), [OpenDrop](https://github.com/seemoo-lab/opendrop) / [OWL](https://github.com/seemoo-lab/owl) | Experimental native-ecosystem file interoperability | Optional adapters/compatibility research; test both directions, prefer public APIs, account for hardware and OS limitations. OWL is archived. |
| [Deskflow](https://github.com/deskflow/deskflow), [scrcpy](https://github.com/Genymobile/scrcpy), [RustDesk](https://github.com/rustdesk/rustdesk) | Shared keyboard/mouse, Android mirroring/control, remote desktop | Evaluate separate consent-based sessions instead of building all screen and input functionality from scratch. |

**Reuse strategy:** compose these pieces, not a fork of a single app. Own the symmetric peer/capability model, policy, clipboard/object semantics and transport broker. Begin with existing KDE Connect and LocalSend peers; evaluate Iroh/iroh-blobs for Fabric-native transfers. Keep any native or third-party protocol behind a replaceable adapter; do not claim seamless handover between incompatible protocols.

See [detailed comparison, reuse paths, license/maintenance notes and prioritized experiments](docs/REFERENCES.md). These are documented upstream capabilities and proposals, not tested Fabric features. Review the actual component license (especially GPL/AGPL), version, dependencies and distribution before copying or linking code.

Follow-up: [#2 — Prototype existing continuity adapters and choose reusable transport components](https://github.com/nvrOS/device-fabric/issues/2).

## Status

Specification/research seed; implementation choices are intentionally not frozen.

See:
- [Seed specification](docs/SPEC.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Transport broker](docs/TRANSPORTS.md)
- [Interop research](docs/INTEROP.md)
- [Existing projects and reuse assessment](docs/REFERENCES.md)
