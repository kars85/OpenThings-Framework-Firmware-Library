# Project awareness — OpenThings-Framework-Firmware-Library (OTF)

This C++ library provides an embedded **HTTP server + OpenThings Cloud (OTC) WebSocket remote-access** layer. Its primary consumer is **OpenSprinkler-Firmware**, which builds its entire web API on this library's public types — a change to the public API here can break every handler in the firmware.

## Coupling (consult before changing the public API)

- **Canonical reference:** [`ARCHITECTURE.md`](ARCHITECTURE.md) — architecture, public API, and the exact firmware integration (with `file:line` on both sides).
- **Consumer-side counterpart (firmware repo):** `OpenSprinkler-Firmware/docs/otf-integration.md` — the firmware's coupling table and "what breaks if either side changes."
- The firmware pins this library at `^0.2.0` (`OpenSprinkler-Firmware/platformio.ini`) and uses `OTF::Request`/`OTF::Response` (`OTF_PARAMS_DEF`), `on(...)`, `loop()`, `getCloudStatus()`.

## The rule
Treat the public surface — `OpenThingsFramework` constructors, `on()`/`onMissingPage()`, `Request`/`Response`, `CLOUD_STATUS` — as a contract. Changes to it (or a major version bump) must be reflected in `ARCHITECTURE.md` **and** the firmware's `docs/otf-integration.md`, updated together. The three-repo map lives at `OpenSprinkler-Firmware/docs/ecosystem.md`.

## Known caveat
The `wss`/TLS path (`connectSecure`) is currently commented out (`OpenThingsFramework.cpp:62/64`); the cloud link is plaintext `ws://`. See `ARCHITECTURE.md` §8.

## Verification discipline
Verify against source with `file:line` rather than relying on recalled state.
