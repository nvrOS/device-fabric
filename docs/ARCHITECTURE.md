# Architecture sketch

```text
                   ┌─────────────────────────────┐
                   │        Platform UI          │
                   │ iOS Share / Linux GUI / CLI │
                   └──────────────┬──────────────┘
                                  │
                   ┌──────────────▼──────────────┐
                   │      Platform adapter       │
                   │ clipboard • files • intents │
                   └──────────────┬──────────────┘
                                  │
              ┌───────────────────▼───────────────────┐
              │            Fabric core               │
              │ object model • shelf • transfer FSM  │
              └──────────────┬──────────────┬─────────┘
                             │              │
                 ┌───────────▼──────┐ ┌────▼───────────┐
                 │ Identity / trust │ │ Object storage │
                 │ keys • pairing   │ │ chunks • cache │
                 └───────────┬──────┘ └────┬───────────┘
                             │             │
                         ┌───▼─────────────▼───┐
                         │ Session / protocol  │
                         │ auth • capabilities │
                         └──────────┬──────────┘
                                    │
                    ┌───────────────▼───────────────┐
                    │      Pluggable transports     │
                    │ LAN • overlay • relay • future│
                    └───────────────────────────────┘
```

## Candidate implementation split

A future implementation should prefer a small portable core with thin platform adapters.

Possible shape, not yet a commitment:

- `core/` — protocol, object model, crypto/session state.
- `daemon/` — long-running peer service for desktop/server systems.
- `cli/` — terminal client.
- `platform/linux/`
- `platform/apple/`
- `protocol/` — versioned schemas/test vectors.
- `docs/` — threat model, protocol and UX specifications.

Rust is a plausible core language because it can target Linux and Apple platforms and is suitable for an eventual OS component, but the repository intentionally does not lock that choice yet.

## Important future work

- threat model before remote relay;
- protocol framing and serialization choice;
- rendezvous/NAT traversal design;
- iOS background limitations prototype;
- Wayland clipboard integration matrix;
- end-to-end latency benchmark harness;
- interoperable test vectors so a future OS implementation is not coupled to today's app code.
