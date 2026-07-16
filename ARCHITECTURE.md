# OpenThings Framework — Firmware Library: Architecture & Integration Reference

> A thorough, source-grounded reference for the **OpenThings-Framework-Firmware-Library** (OTF) and exactly how **OpenSprinkler-Firmware** consumes it. Every claim is cited as `file:line`. Library refs are relative to this repo; firmware refs are to `OpenSprinkler-Firmware` (paths prefixed `OpenSprinkler-Firmware/`).

---

## 1. Identity & purpose

| | |
|---|---|
| **Name** | `OpenThings-Framework-Firmware-Library` (`library.json:2`) |
| **Version** | `0.2.1` (`library.json:3`) |
| **Author** | `rayshobby` (Ray Wang / OpenSprinkler) (`library.json:4`) |
| **Upstream** | `github.com/OpenThingsIO/OpenThings-Framework-Firmware-Library` |
| **License** | GNU GPL v3 (`LICENSE.md:1`) |
| **Runtime dependency** | `links2004/WebSockets @ ^2.7.2` (Arduino targets) (`library.json:6`); `tiny_websockets` on Linux |

**What it is** (`README.md`): a single interface that handles HTTP requests made **directly to the controller** *and* requests **forwarded to the controller over a WebSocket** from the OpenThings Cloud. In other words, OTF is a small, single-threaded, poll-driven embedded **HTTP server** with an optional **cloud reverse-tunnel** so a device behind NAT can be reached remotely without port-forwarding.

It is consumed as a **compile-time library**, not a network service — the firmware links it and registers route callbacks against it.

---

## 2. Architecture

OTF is **single-threaded and poll-driven**: there are no tasks or threads; all work happens when the host calls `loop()`. Two ingress paths converge on one route table.

```
                         OTF::OpenThingsFramework
   ┌───────────────────────────────────────────────────────────────────┐
   │                                                                     │
   │   LOCAL INGRESS                         CLOUD INGRESS (optional)     │
   │   ┌────────────────────┐                ┌──────────────────────────┐│
   │   │ LocalServer (ABC)  │                │ WebsocketClient          ││
   │   │  Esp8266LocalServer│                │  ws(s)://<host>:<port>    ││
   │   │  Esp32LocalServer  │                │  /socket/v1?deviceKey=…   ││
   │   │  LinuxLocalServer  │                │                          ││
   │   │   └ etherport (BSD)│                │  recv "FWD: <id>\r\n<req>"││
   │   └─────────┬──────────┘                │  send "RES: <id>\r\n<res>"││
   │             │ acceptClient()/read       └────────────┬─────────────┘│
   │             ▼                                          ▼             │
   │        ┌─────────────────────────────────────────────────┐         │
   │        │ Request(parse)  →  fillResponse()  →  Response    │         │
   │        │ headerBuffer (1024 B)        responseBuffer (4096)│         │
   │        └───────────────────────┬─────────────────────────┘         │
   │                                 ▼                                    │
   │            LinkedMap<callback_t> keyed by "<methodDigit><path>"      │
   │                          + missingPageCallback (404)                 │
   └───────────────────────────────────────────────────────────────────┘
```

**Layering:**
1. **`OpenThingsFramework`** — orchestrator: owns the local server, the optional WebSocket, the route table, and the request→response pipeline (`OpenThingsFramework.h:56`).
2. **`LocalServer` / `LocalClient`** — abstract per-platform TCP server/socket (`LocalServer.h:13,52`); concrete: `Esp8266LocalServer`, `Esp32LocalServer`, `LinuxLocalServer` (the last backed by `etherport.cpp` BSD sockets).
3. **`WebsocketClient`** — cloud tunnel client; dual backend (`Websocket.h:48` Arduino over links2004 `WebSocketsClient`; `Websocket.h:216` Linux over `tiny_websockets`).
4. **`Request` / `Response`** — HTTP message parse/build (`Request.h`, `Response.h`).
5. **Utilities** — `StringBuilder` (bounded response buffer), `LinkedMap` (tiny ordered map for routes/headers/query).

---

## 3. Core API

### 3.1 `OTF::OpenThingsFramework`

Non-copyable, non-movable (all four special members `=delete`, `OpenThingsFramework.h:88-91`). The concrete local-server type is chosen at compile time by macro (`OpenThingsFramework.h:10-21`):

```cpp
#if   defined(ESP8266) #define LOCAL_SERVER_CLASS Esp8266LocalServer
#elif defined(ESP32)   #define LOCAL_SERVER_CLASS Esp32LocalServer
#else                  #define LOCAL_SERVER_CLASS LinuxLocalServer   // non-Arduino
#endif
```

**Constructors**

| Mode | Signature | Ref |
|---|---|---|
| Local-only | `OpenThingsFramework(uint16_t port, char *hdBuffer = NULL, int hdBufferSize = HEADERS_BUFFER_SIZE)` | `OpenThingsFramework.h:84` |
| Local + cloud (Arduino) | `OpenThingsFramework(uint16_t port, const String &wsHost, uint16_t wsPort, const String &deviceKey, bool useSsl, char *hdBuffer = NULL, int hdBufferSize = …)` | `OpenThingsFramework.h:104` |
| Local + cloud (Linux) | same with `const char*` strings | `OpenThingsFramework.h:107` |

The cloud constructor **delegates** to the local-only constructor (`OpenThingsFramework.cpp:45,48`), then sets `cloudStatus = UNABLE_TO_CONNECT`, allocates the `WebsocketClient`, registers an `onEvent` lambda, connects to `/socket/v1?deviceKey=<key>`, and sets reconnect + heartbeat (`OpenThingsFramework.cpp:50-77`).

The optional `hdBuffer`/`hdBufferSize` lets the caller supply an **external header buffer** instead of heap-allocating — the firmware passes its shared `ether_buffer` (see §6).

**Methods**

| Method | Purpose | Ref |
|---|---|---|
| `void on(const char *path, callback_t, HTTPMethod = HTTP_ANY)` | Register a route handler | `OpenThingsFramework.h:117` |
| `void on(const __FlashStringHelper *path, …)` | Flash-string overload (Arduino) | `OpenThingsFramework.h:126` |
| `void onMissingPage(callback_t)` | Register the 404 handler | `OpenThingsFramework.h:132` |
| `void loop()` | Pump local server + WebSocket; **must be called frequently** | `OpenThingsFramework.h:134` |
| `CLOUD_STATUS getCloudStatus()` | Current tunnel state | `OpenThingsFramework.h:137` |
| `uint32_t getTimeSinceLastCloudStatusChange()` | ms since last status change | `OpenThingsFramework.h:140` |

`callback_t` = `void (*)(const Request&, Response&)` (`OpenThingsFramework.h:43`). Routes are stored in a `LinkedMap` under a key of the form `"<methodDigit><path>"` (`OpenThingsFramework.cpp:80-86`, `makeStoredKey`), so the same path can carry distinct handlers per HTTP method.

`CLOUD_STATUS` (`OpenThingsFramework.h:46-55`): `NOT_ENABLED` (no token / local-only), `UNABLE_TO_CONNECT` (never connected), `DISCONNECTED` (was connected, dropped), `CONNECTED`.

### 3.2 `OTF::Request` (read-only view, parsed by OTF)

Constructed privately by the framework (`Request.h` — `friend class OpenThingsFramework`). Accessors (`Request.h:101-159`):

- `char *getPath() const`
- `char *getQueryParameter(const char *key) const` (decoded, or `NULL`)
- `char *getHeader(const char *key) const` (key is **lowercase**)
- `char *getBody() const` / `size_t getBodyLength() const` — **body is NOT null-terminated** and may contain NULs
- `RequestType getType() const` — `INVALID` | `NORMAL`
- `bool isCloudRequest() const` — **`true` means the request arrived via the cloud tunnel and is already OTC-token-authenticated** (`Request.h:152-158`)

`HTTPMethod` enum: `HTTP_ANY, HTTP_GET, HTTP_POST, HTTP_PUT, HTTP_PATCH, HTTP_DELETE, HTTP_OPTIONS` (`Request.h:34-42`).

### 3.3 `OTF::Response` (builder, extends `StringBuilder`)

A bounded builder with a **strict write-ordering state machine** (`CREATED → STATUS_WRITTEN → HEADERS_WRITTEN → BODY_WRITTEN`, `Response.h:25-31`). The backing buffer is `RESPONSE_BUFFER_SIZE = 4096` (`Response.h:16`). `StringBuilder` also supports an **optional streaming mode** — `stream_write`/`stream_flush`/`stream_end` callbacks (`StringBuilder.hpp:21-42`) — that flushes chunks to the transport so a response can exceed 4096 bytes; when streaming is **not** enabled, an overflow is silently swallowed and the builder is marked invalid (checked after the whole string is built, `StringBuilder.hpp:26-30`).

- `writeStatus(uint16_t)` / `writeStatus(code, message)` — must be first (`Response.h:42-52`)
- `writeHeader(name, value)` — after status, before body; repeat-name appends (`Response.h:60-66`)
- `writeBodyChunk(format, …)` — `sprintf`-style body append (`Response.h:74`)
- `writeBodyData(data, max_length)` — raw bytes (`Response.h:75`)

### 3.4 Platform & utility classes

- **`LocalServer`/`LocalClient`** abstract interface (`LocalServer.h`): `acceptClient()`, `begin()`; client `dataAvailable/readBytes/readBytesUntil/print/write/setTimeout/flush/stop`.
- **`etherport.{h,cpp}`** — Linux/OSPi BSD-socket backing for `LinuxLocalServer`.
- **`WebsocketClient`** (`Websocket.h`) — wraps `enableHeartbeat`, `setReconnectInterval`, `connect`, `connectSecure`, `onEvent`; two implementations selected per platform.
- **`StringBuilder`** (`StringBuilder.hpp`) — fixed-capacity string assembly (the `Response` body).
- **`LinkedMap<V>`** (`LinkedMap.h`) — minimal singly-linked ordered map used for routes, headers, and query params.

---

## 4. Platform support matrix

| Target | Local server | WebSocket backend | Notes |
|---|---|---|---|
| **ESP8266** | `Esp8266LocalServer` | links2004 `WebSocketsClient` (`Websocket.h:48`) | Arduino core |
| **ESP32** | `Esp32LocalServer` | links2004 `WebSocketsClient` | Arduino core |
| **Linux / OSPi** | `LinuxLocalServer` + `etherport` | `tiny_websockets` (`Websocket.h:216`) | POSIX sockets; OpenSSL for `wss` |
| **AVR (ATmega1284)** | — | — | **Not supported.** OTF is excluded; firmware gates it with `USE_OTF` (see §6) |

---

## 5. OpenThings Cloud (OTC) remote-access model

When constructed with a device key, OTF opens a persistent WebSocket to the OTC server and the cloud acts as a **reverse proxy / relay**:

- **Connect URL:** `/socket/v1?deviceKey=<deviceKey>` (`OpenThingsFramework.cpp:66,68`). The device key both identifies and authenticates the device.
- **Forward framing:** the cloud relays an inbound HTTP request as a WebSocket text message prefixed `FWD: <requestId>\r\n` followed by the raw HTTP request (`OpenThingsFramework.cpp:317`). OTF parses the request, runs the matching route, and replies with `RES: <requestId>\r\n` + the raw HTTP response (`OpenThingsFramework.cpp:343,353`). The `requestId` correlates response to request across the multiplexed tunnel.
- **Liveness:** reconnect interval `WEBSOCKET_RECONNECT_INTERVAL`, heartbeat ping every **15 s**, **5 s** timeout, **1** missed ping = disconnect (`OpenThingsFramework.cpp:75-77`).
- **Pre-authentication:** requests arriving via the tunnel are marked `cloudRequest = true`; `Request::isCloudRequest()` returns `true`, signaling the handler that OTC already validated the token (`Request.h:152-158`).
- **⚠️ TLS caveat:** the `useSsl` branch's `connectSecure(...)` call is **commented out** (`OpenThingsFramework.cpp:62,64`). With `useSsl=true` the framework logs intent but does **not** open a connection. In practice callers pass `useSsl=false` (the firmware does — §6), so the cloud link is plain `ws://`. Treat `wss` as not-yet-wired in this version.

---

## 6. Integration with OpenSprinkler-Firmware

### 6.1 Compile-time gating — `USE_OTF`

The firmware enables OTF outside `OS_AVR` and excludes it on AVR (`OpenSprinkler-Firmware/defines.h:190-196`). Its active OTF targets are ESP8266, OSPi/Linux, and native DEMO. Although this library implements an ESP32 backend, OpenSprinkler-Firmware currently has no ESP32 PlatformIO environment or hardware branch, so ESP32 is a library capability rather than a supported firmware target. The header is pulled in at `OpenSprinkler-Firmware/OpenSprinkler.h:48,66`, and the global handle is declared `extern OTF::OpenThingsFramework *otf;` (`OpenSprinkler.h:122`).

### 6.2 Dependency wiring

`OpenSprinkler-Firmware/platformio.ini:24`:
```
https://github.com/OpenThingsIO/OpenThings-Framework-Firmware-Library @ ^0.2.0
```
That is the ESP8266 dependency path. The constraint accepts this library's current
`0.2.1` manifest (`library.json:3`), but the Firmware repository does not lock the
exact resolved Git commit. Native DEMO/Linux uses a separate upstream submodule and
currently pins gitlink
`OpenThingsIO/OpenThings-Framework-Firmware-Library@4e93061538da197e1820c7b325a3c996ff7851ea`
(`OpenSprinkler-Firmware/.gitmodules`, git tree, and `build.sh:48-65`). The
`links2004/WebSockets` runtime dependency is pulled transitively on Arduino targets.

**Phase 0 revision record (2026-07-16):** the intended fork review candidate is
`kars85/OpenThings-Framework-Firmware-Library@75fe760187ac932e56876e1954540089686d6082`,
verified against the fork's `origin/master`. This record does not move either
dependency. Before the Firmware changes its PlatformIO constraint or native gitlink,
Phase 4 must build ESP8266 and retained DEMO against that same exact revision.

### 6.3 Instantiation (local vs cloud)

The firmware picks the constructor based on the **OTC config** (`otc.en` enabled and a token of at least `DEFAULT_OTC_TOKEN_LENGTH`):

- ESP8266 path: `OpenSprinkler-Firmware/OpenSprinkler.cpp:543` (remote) / `:546` (local-only)
- Linux/DEMO path: `OpenSprinkler-Firmware/OpenSprinkler.cpp:751` (remote) / `:754` (local-only)

```cpp
// remote (cloud) — OpenSprinkler.cpp:543
otf = new OTF::OpenThingsFramework(httpport, otc.server, otc.port, otc.token, false, ether_buffer, ETHER_BUFFER_SIZE);
// local-only — OpenSprinkler.cpp:546
otf = new OTF::OpenThingsFramework(httpport, ether_buffer, ETHER_BUFFER_SIZE);
```

Note `useSsl=false` is passed (consistent with the §5 TLS caveat). The OTC server defaults are `ws.cloud.openthings.io` / `cloud.openthings.io` (`defines.h:161-163`).

### 6.4 Shared buffer

The firmware passes its global `ether_buffer` (size `ETHER_BUFFER_SIZE`) as OTF's external `hdBuffer`, so OTF does not allocate a separate 1024 B header buffer. This couples OTF's request-line/header capacity to the platform's `ETHER_BUFFER_SIZE` (2048 on ESP, 16384 on OSPi).

### 6.5 Route registration — the handler pattern

Every web endpoint is an `OTF_PARAMS_DEF` function. On OTF builds that macro expands to `const OTF::Request &req, OTF::Response &res` (`OpenSprinkler-Firmware/opensprinkler_server.cpp:35`); on non-OTF builds it's empty (`:41`) — the same handler bodies compile against both the OTF server and the legacy AVR server.

Handlers are registered in `start_server_client()` (ESP) and `initialize_otf()` (Linux):
```cpp
// opensprinkler_server.cpp:2334
otf->on("/", server_home);
otf->on("/index.html", server_home);
otf->on("/update", on_firmware_update, OTF::HTTP_GET);
// 2-char API endpoints (/cv, /jc, /cs, …) from the urls[] table:
for (i=0; i<sizeof(urls)/sizeof(URLHandler); i++) { … otf->on(uri, urls[i]); }   // :2343-2348
```
AP (Wi-Fi setup) mode registers a different set and a missing-page handler: `otf->onMissingPage(on_ap_home)` (`opensprinkler_server.cpp:2361-2368`).

### 6.6 Loop integration

The firmware drives OTF from its main loop and around blocking sections: `if(otf) otf->loop();` (`OpenSprinkler-Firmware/main.cpp:709,717,731,782`). Each call services the local server and the cloud tunnel.

### 6.7 Cloud status surfaced to the UI/app

The controller status JSON `/jc` reports the live tunnel state as `otcs` via `otf->getCloudStatus()` (`OpenSprinkler-Firmware/opensprinkler_server.cpp:1269`), and `main.cpp:324-341` switches on the same enum for on-device display/diagnostics.

### 6.8 Authentication boundary

A cloud-forwarded request is flagged `isCloudRequest()==true`, meaning OTC already authenticated the device key. **However, the firmware does not treat that as app-level auth:** the `isCloudRequest()` short-circuit in `process_password` is **commented out** (`OpenSprinkler-Firmware/opensprinkler_server.cpp:406-408`), so every request — local or cloud — must still pass the `pw` query-parameter check via `os.password_verify()` (`:410-411`), unless `IOPT_IGNORE_PASSWORD` is set. (Earlier code auto-accepted cloud requests; that behavior is currently disabled.)

### 6.9 Interconnect at a glance

```mermaid
flowchart LR
  subgraph Cloud["OpenThings Cloud (OTC)"]
    OTC["ws.cloud.openthings.io<br/>/socket/v1?deviceKey="]
  end
  App["Mobile app /<br/>browser"] -->|HTTPS| OTC
  App -->|LAN HTTP| LS
  OTC <-->|"WebSocket<br/>FWD:/RES: framing"| WS

  subgraph FW["OpenSprinkler-Firmware (ESP/OSPi)"]
    direction TB
    OTF["OTF::OpenThingsFramework *otf<br/>(OpenSprinkler.cpp:543/546)"]
    WS["WebsocketClient"] --- OTF
    LS["LocalServer :httpport"] --- OTF
    OTF -->|"on(path, handler)"| RT["route table"]
    RT --> H["OTF_PARAMS_DEF handlers<br/>server_json_controller, server_change_values, …<br/>(opensprinkler_server.cpp)"]
    H -->|"req.getQueryParameter()/<br/>res.writeStatus/writeBodyChunk"| OTF
  end
  Loop["main.cpp loop → otf->loop()"] -.drives.-> OTF
```

```mermaid
sequenceDiagram
  participant App
  participant OTC as OpenThings Cloud
  participant OTF as otf (firmware)
  participant H as Handler (opensprinkler_server.cpp)
  App->>OTC: HTTPS GET /jc?pw=…
  OTC-->>OTF: WS "FWD: <id>\r\n GET /jc …"
  Note over OTF: loop() → parse Request (isCloudRequest=true)
  OTF->>H: server_json_controller(req,res)
  H->>OTF: res.writeStatus(200); res.writeBodyChunk(json)
  OTF-->>OTC: WS "RES: <id>\r\n HTTP/1.1 200 …"
  OTC-->>App: HTTPS 200 (json)
```

---

## 7. Buffers & limits

| Constant | Value | Where | Meaning |
|---|---|---|---|
| `HEADERS_BUFFER_SIZE` | 1024 | `OpenThingsFramework.h:43` | request line + headers (body excluded); larger requests discarded |
| `RESPONSE_BUFFER_SIZE` | 4096 | `Response.h:16` | max response message size |
| `ETHER_BUFFER_SIZE` | 2048 (ESP) / 16384 (OSPi) | `OpenSprinkler-Firmware/defines.h` | firmware buffer passed to OTF as `hdBuffer` |

---

## 8. Known gaps / caveats

- **`wss`/TLS to the cloud is not wired** — `connectSecure` is commented out (`OpenThingsFramework.cpp:62,64`); only `ws://` works in 0.2.1.
- **README TODOs** (`README.md`): OTA firmware-update support, debug-logging cleanup, and tests are listed as outstanding.
- **No automated tests** in the library (consistent with the firmware's own zero-test posture).
- **Request body is not null-terminated** (`Request.h:139-141`) — handlers must use `getBodyLength()`.
- **Single in-flight local client** — `acceptClient()` closes the active client before accepting a new one (`LocalServer.h:46-50`); OTF serves one request at a time.

---

*Source-grounded reference produced via multi-AI research (Claude + Codex + Gemini/Qwen) with every claim verified against the actual source on both repos. Library: `C:\Dev\OpenThings-Framework-Firmware-Library` (v0.2.1, GPLv3). Consumer: `C:\Dev\OpenSprinkler-Firmware`.*
