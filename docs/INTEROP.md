# Interoperability research program

## Why this exists

Cross-device copy/paste and file transfer are still unreliable even inside single-vendor ecosystems, and cross-ecosystem behavior is worse. The project should turn that frustration into an empirical compatibility lab rather than assume one vendor's design is the model to copy.

Every test should record discovery time, handshake time, transfer latency/throughput, failure state, network topology, hotspot/tethering state, Internet availability, device sleep/lock state and recovery behavior.

## Apple

Research:
- AirDrop discovery/data path and AWDL behavior;
- OpenDrop/opendrop-rs + OWL as Linux interoperability references;
- behavior with Personal Hotspot, no Internet, different Wi‑Fi topology, locked/sleeping peers;
- public Share/Continuity APIs versus private protocol behavior;
- Universal Clipboard prerequisites, latency, expiry and failure modes.

Apple documents Universal Clipboard as requiring nearby devices on the same Apple Account with Wi‑Fi, Bluetooth and Handoff enabled. Internet is not explicitly documented as a prerequisite, so the observed failures during hotspot use need measurement rather than assumption.

Goal: use native AirDrop/Continuity when accessible and healthy, while providing an independent fallback.

## Android

### Pixel
Use Pixel as the reference implementation for current Quick Share and AirDrop-compatible sharing. Measure direct transfer, screen/visibility requirements, offline behavior and fallback behavior.

### Xiaomi / HyperOS
Treat Xiaomi as a separate compatibility target, not “generic Android”. Record model/HyperOS/version-specific behavior, Quick Share support, vendor battery restrictions and share-sheet/background limitations.

### Next
Samsung, OPPO/OnePlus, Vivo, Honor, Motorola and Transsion.

Google's current support documentation says AirDrop-compatible Quick Share is available on Pixel 8a+ and selected devices from several of these vendors; this makes native-adapter interoperability worth testing before inventing a replacement path.

## Linux

Maintain a matrix by compositor/desktop:
- Hyprland/wlroots ecosystem;
- GNOME;
- KDE Plasma;
- headless.

Test clipboard MIME behavior, portal integration, discovery, AWDL experiments and system suspend/resume.

## Test matrix highlights

- same Wi‑Fi;
- different access points on same LAN;
- one phone providing hotspot;
- no WAN/Internet;
- CGNAT mobile network;
- IPv6-only / dual stack;
- Bluetooth only;
- USB cable;
- Ethernet;
- sender/receiver locked;
- peer wakes mid-transfer;
- large file interrupted and resumed on another path;
- three or more peers where content could potentially be sourced from more than one trusted device.

## Research output

For every ecosystem/protocol maintain:
- packet/discovery notes where lawful and practical;
- public/private API boundary;
- reproducible failure cases;
- compatibility table;
- known workarounds;
- adapter feasibility;
- benchmark traces;
- upstream/reference projects and licenses.

The end product should explain not only *how to send an object*, but why a path failed and what path recovered it.
