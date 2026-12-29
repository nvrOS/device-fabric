# Existing projects and reuse assessment

Desk research, 2026-12-30. This is a decision shortlist, not a device-tested compatibility report. See [#1](https://github.com/nvrOS/device-fabric/issues/1) for the continuity feature matrix and [#2](https://github.com/nvrOS/device-fabric/issues/2) for implementation spikes; links resolve after repository transfer via the project issue tracker.

## 1. Product comparison

Treat supported features and directions per platform, not per brand. A check in an upstream README is not proof that a feature works in both directions, while locked, offline, or in the background.

| Project | Documented strength | Gap relative to Fabric | Reuse approach |
| --- | --- | --- | --- |
| [KDE Connect](https://github.com/KDE/kdeconnect-kde) | Clipboard, files/URLs, Android notifications and SMS actions, media and touchpad/keyboard; TLS; extensible plugins | Incomplete feature parity across platforms; LAN focus, iOS restrictions, no documented Fabric-style migration of one object among unrelated protocols | **P0: reuse installed daemon + D-Bus and CLI**, use protocol/plugin model as architectural reference |
| [GSConnect](https://github.com/GSConnect/gnome-shell-extension-gsconnect) / [Valent](https://github.com/andyholmes/valent) | KDE Connect-compatible GNOME implementations | GSConnect depends on GNOME Shell, community-maintained; Valent describes itself as alpha | P0: compare GNOME/Wayland integration and reuse one existing peer/daemon, not both concurrently |
| [Continoid](https://github.com/continoid/continoid) | Android/macOS continuity, reverse screen interaction, USB and Wi-Fi handover, offline queues, code/call/SMS UX | No general Linux/iOS target; notification/telephony roles asymmetric | P1: behavior and protocol-design benchmark, external interoperability only if practical |
| [LocalSend](https://github.com/localsend/localsend) | Cross-platform ad hoc local file/text transfer; iOS, Android, macOS, Linux, native sharing; separately documented reverse-download API | No general persistent cross-device clipboard/notification/device-state substrate | **P0: reuse Rust core or CLI as an adapter**, rather than rewrite its protocol |
| [PairDrop](https://github.com/schlagmichdoch/PairDrop) | Browser/PWA file and text transfers, pairing, temporary rooms, WebRTC and TURN | Browser lifecycle/background constraints; not system continuity | P1: web/guest fallback via external instance; independent UI for Fabric |
| [Syncthing](https://github.com/syncthing/syncthing) | Durable continuous folder replication, block exchange, conflict copies and versioning | Different sync semantics from transient clipboard or one-shot transfer; iOS continuous background parity not assumed | P1: optional daemon/API integration; no required dependency |
| [Magic Wormhole](https://github.com/magic-wormhole/magic-wormhole) | One-time, human-verifiable code-based file/text transfer; CLI/library | Not a persistent device fabric and uses mailbox/rendezvous services | P1: guest/onboarding alternative; compare existing implementations |
| [AirDrop](https://support.apple.com/guide/iphone/use-airdrop-iphcd8b9f0af/ios) / [Quick Share](https://support.google.com/android/answer/9286773) | OS-native proximity/file sharing | Closed ecosystem boundaries, limited public exposure; feature availability differs by device and OS | P1/P2: delegate via public platform integration where supported; independently verify direction and failure behavior |
| [NearDrop](https://github.com/grishka/NearDrop) / [RQuickShare](https://github.com/Martichou/rquickshare) | Unofficial Quick Share implementations for macOS / Linux and macOS | LAN restrictions; native compatibility may evolve; visibility and reverse-direction behavior need live testing | P2: optional interop adapter/reference, not a core dependency |
| [OpenDrop](https://github.com/seemoo-lab/opendrop) / [OWL](https://github.com/seemoo-lab/owl) | Experimental AirDrop and AWDL implementations | OWL is archived; specific Wi-Fi hardware/OS support and compatibility risks | P2: isolated lab/reference only, public interfaces and authorized devices; no credential extraction |
| [Deskflow](https://github.com/deskflow/deskflow) | Keyboard/mouse sharing and clipboard across computers; Wayland support | Not video/screen sharing or mobile continuity | P2: separate installed input-sharing component, assess consent and supported directions |
| [scrcpy](https://github.com/Genymobile/scrcpy) | Android screen/audio mirroring and computer-to-Android control; bidirectional copy/paste | Requires explicitly authorized device debugging for typical capture/control; does not solve phone-to-desktop interaction or iOS | P2: optional developer-device tool or independently review reusable components, no default privileged access |
| [RustDesk](https://github.com/rustdesk/rustdesk) | Remote desktop client and self-hosting ecosystem | Not a multi-peer object broker; remote-control permissions and host/client support vary | P2: existing separate remote-session application; don't reproduce its control stack unnecessarily |

**KDE Connect is the closest functional comparator.** The [desktop architecture](https://github.com/KDE/kdeconnect-kde/blob/master/README.md#how-does-it-work) separates transport providers, devices, packets and feature plugins; the UI-independent core exposes D-Bus. Its [Android](https://github.com/KDE/kdeconnect-android) and [Apple](https://github.com/KDE/kdeconnect-ios) clients can be tested with an existing Linux daemon before writing ours. The Apple client explicitly documents iOS background suspension and missing access to other apps' notifications. Some KDE desktop documentation and release availability differ; validate the exact macOS client version. Use feature/direction negotiation, not an unqualified promise of parity.

## 2. Concrete component reuse shortlist

| Fabric layer | Candidate and evidence | Integration decision to test |
| --- | --- | --- |
| Existing continuity peers | [KDE D-Bus bindings](https://github.com/KDE/kdeconnect-kde/tree/master/dbusinterfaces), [kdeconnect-cli](https://github.com/KDE/kdeconnect-kde/tree/master/cli), [Valent API](https://valent.andyholmes.ca/documentation) | Call an installed daemon through local IPC; map typed capabilities into Fabric's object API. Avoid directly linking the GPL core before a project license decision. Do not infer permission to use privileged plugins. |
| LocalSend adapter | [Rust workspace](https://github.com/localsend/localsend/blob/main/Cargo.toml), [packages/core](https://github.com/localsend/localsend/tree/main/packages/core), [library manifest](https://github.com/localsend/localsend/blob/main/packages/core/Cargo.toml), [CLI](https://github.com/localsend/localsend/tree/main/cli), [wire specification](https://github.com/localsend/protocol) | The app already declares crate `localsend` and a CLI dependency on that crate; optional discovery, multicast, HTTP, crypto and WebRTC features are exposed. Pin a revision and first test the CLI; then a direct dependency on the core if support, license and trust review pass. Implement only the adapter/UX glue. |
| Native transport (Rust candidate) | [Iroh](https://github.com/n0-computer/iroh), [docs](https://iroh.computer/docs) | Strong first candidate: key-addressed encrypted QUIC connections, direct connectivity where possible, relay fallback, streams. Keep Fabric's broker abstract; independently test local offline behavior, relay policy, link changes, mobile lifecycle and IPv6/CGNAT. Iroh does not automatically integrate AirDrop/USB-native protocols or grant feature permissions. |
| Verified object transfer | [iroh-blobs](https://github.com/n0-computer/iroh-blobs), [manifest](https://github.com/n0-computer/iroh-blobs/blob/main/Cargo.toml) | Existing BLAKE3-based verified range and blob-sequence transfer can replace a custom chunk protocol for Fabric-native peers. Test persistent verified resume and provider authorization. Upstream main explicitly warns of pre-production status; compare a recommended stable compatible version before selection. |
| Durable folder replication | [Syncthing](https://github.com/syncthing/syncthing) and [REST API](https://docs.syncthing.net/dev/rest.html), [BEP](https://docs.syncthing.net/specs/bep-v1.html) | Optional installed daemon; manage only explicitly selected folders, inspect status, control versioning and conflicts. Don't confuse replication/deletions with one-shot sends. |
| Existing overlay connectivity | [Tailscale](https://github.com/tailscale/tailscale) / [Headscale](https://github.com/juanfont/headscale) | Treat an existing user-approved overlay as an IP path, independent of Fabric trust; don't require a VPN or bind Fabric's protocol to its control plane. |
| Nearby transport | [Google Nearby](https://github.com/google/nearby) | Apache-licensed nearby discovery/connectivity code; evaluate supported public API/platform combinations. It is not automatically a Quick Share wire adapter. |
| Guest transfer | [Magic Wormhole](https://github.com/magic-wormhole/magic-wormhole) or [PairDrop](https://github.com/schlagmichdoch/PairDrop) | Use an existing library/CLI for a separate explicit guest flow or link to a self-hosted browser transfer service. Do not mix unauthenticated guests into permanent device trust. |
| Platform-native input/capture | [Deskflow](https://github.com/deskflow/deskflow), [scrcpy](https://github.com/Genymobile/scrcpy), [RustDesk](https://github.com/rustdesk/rustdesk) | Reuse separate consent-based sessions where suitable. Do not make capture/input a transport requirement; never grant unattended access implicitly. |
| Platform integration | KDE/GSConnect/Valent, native share sheets, desktop clipboard/portal APIs | Study existing user experience and API limits; keep small independent adapters and expose unsupported/manual states. |

## 3. License and maintenance gate

These are upstream classifications, not a final legal opinion or guarantee of component-level compatibility. Fabric has not chosen its distribution license; public source is not automatically permission to combine arbitrary components. Check the exact revision, file notices, transitive dependencies and distribution obligations before import.

- **Permissive starting points:** LocalSend app (Apache-2.0; verify Rust core and separately published protocol repository), Iroh and iroh-blobs (MIT OR Apache-2.0), Magic Wormhole (MIT), Google Nearby and scrcpy (Apache-2.0), Tailscale (BSD-3-Clause). NearDrop's repository advertises Unlicense; verify dependency and platform issues.
- **File-level copyleft:** Syncthing (MPL-2.0); prefer daemon/API integration and review modified files.
- **Copyleft / separately integrated first:** KDE Connect desktop (mixed GPL v2/v3 terms per file), Android (GPL), KDE Connect Apple client ([GPLv3 + App Store statement](https://github.com/KDE/kdeconnect-ios/blob/master/License.md)), GSConnect (GPL-2.0-or-later), Valent (GPL-3.0-or-later, mixed files), PairDrop (GPL-3.0), Deskflow (GPL-2.0), OpenDrop/OWL/RQuickShare (GPL-3.0), Continoid (AGPL-3.0-only), RustDesk (AGPL-3.0). Prefer documented interfaces, separate processes or independent implementations; assess the actual combined work and do not assume process boundaries automatically resolve license obligations.
- **Maintenance:** Valent labels its API unstable and app alpha; GSConnect relies on community maintenance; OWL is archived; iroh-blobs main has an explicit maturity warning. Test pinned releases and do not make experimental native-protocol implementations foundational.

## 4. Proposed architecture and phased validation

Keep the Fabric trust/capability layer, object semantics, clipboard state, user intent, transfer FSM and route scoring in our own portable core. Reuse upstream implementations at explicit boundaries:

```text
                 Symmetric peer / capability API + platform UI
                                   |
       Fabric core: per-direction grants, events, object IDs, dedupe,
                 conflict policy, transfer state, route broker
                      |                             |
      Native Fabric protocol             Compatibility adapters
      Iroh candidate + blobs             KDE/LocalSend/native share
             |                           Syncthing (folders only)
      LAN / overlay / relay             Explicit interactive sessions
```

Cross-protocol handover is possible only if both paths share a verified Fabric transfer ID and compatible resumable semantics. A third-party adapter without that state offers a new transfer, not transparent migration; the UI must distinguish the two and avoid duplicate delivery. Third-party peer trust must be mapped explicitly, not inherited blindly.

### Experiments in order

1. **P0 — Existing app compatibility:** use a Linux desktop/headless CLI with KDE Connect and LocalSend, Android and iPhone counterparts. Try LocalSend Rust package integration and compare CLI first. Record exactly which share/clipboard/notification operations work in each direction; foreground, background, locked; no WAN. Demonstrate manual iOS send/receive fallback rather than invent a background daemon.
2. **P0 — Native route & transfer spike:** compare Iroh + verified blobs to plain QUIC baseline; Linux↔Linux and Linux↔mobile, same LAN and existing private overlay. Transfer small clipboard payloads and a 1 GB file; switch connections or interrupt/restart, verify ranges, dedupe and end-to-end integrity. Test configured relay disabled vs enabled and log route selection, latency and recovery.
3. **P1 — Durable and guest modes:** use selected folder/Syncthing daemon with versioning; separately test one-time file delivery with Magic Wormhole/browser fallback. Avoid propagating deletes or exposing an entire home directory by default.
4. **P2 — Platform breadth and interactive features:** test public native sharing adapters, isolated interoperability experiments, consent-based screen/control and display scenarios on supported own devices. Record explicit unsupported paths and permission prompts instead of bypassing OS security.

For each prototype capture versions, platforms, direction, permissions, measured latency/setup/throughput, interrupted and offline behavior, licenses, estimated engineering cost, and a go/no-go decision. Do not claim device-tested success until real results are recorded.
