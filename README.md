# Device Fabric

An open device-to-device fabric for moving **clipboard data, files, links and structured objects** between Linux, iPhone/iPad, macOS and future custom operating systems.

The goal is not to clone AirDrop or Universal Clipboard one-for-one. Device Fabric should expose a small, stable protocol and object model that can become a native subsystem of a future desktop/mobile OS while remaining useful today as ordinary apps and CLI tools.

## Initial user experience

- Copy text on one device and paste it on another.
- Share a file, directory, image or URL to another device.
- Keep a small encrypted “shelf” of recent cross-device objects.
- Named registers such as `work`, `ssh`, `todo` for terminal-first workflows.
- CLI primitives: `df copy`, `df paste`, `df send`, `df receive`.
- iOS Share Extension and Shortcuts actions instead of requiring an always-running background process.
- LAN-first discovery; secure remote transport when devices are away from home.
- No mandatory central cloud account.

## Design principles

1. Local-first and offline-capable.
2. End-to-end encrypted between trusted devices.
3. Protocol first: GUI, CLI and OS-native integrations are peers.
4. Content-addressed objects where practical.
5. Explicit capabilities and permissions rather than assuming every peer can do everything.
6. Fast enough that text transfer feels instantaneous on a LAN.
7. Replaceable transports: LAN today, WireGuard/Tailscale-class overlay remotely, native OS transport later.
8. Future-OS friendly: no dependency on Apple/Google/Microsoft identity as the protocol root.

## Status

Specification seed only. No implementation decisions are frozen yet.

See [docs/SPEC.md](docs/SPEC.md) and [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).
