# Migrating from WebSerial v2 to v3

The printing API is unchanged, so most sketches need no changes to their logging code. Work through this list before you ship an update.

## 1. Update the platform and dependencies

| | v3 requires |
| --- | --- |
| ESP32 Arduino core | v3 or later |
| ESPAsyncWebServer | v3.12.1 or later |
| AsyncTCP (ESP32) | v3.5.0 or later |
| ESPAsyncTCP (ESP8266) | v2.0.0 or later |
| RPAsyncTCP (RP2040, RP2350) | v1.3.2 or later |

In PlatformIO, delete `.pio/libdeps` before rebuilding.

## 2. Check your message callback

v2 added a null byte to the end of every message. v3 delivers exactly what was typed.

- `const String&` callback: compare with `==` directly. `startsWith()` still works.
- `uint8_t*, size_t` callback: if you subtracted one from `len`, stop doing so. The data is not null-terminated.

The line ending is chosen in the terminal: LF, CR or CRLF, or none. If one is selected, it is part of the message.

## 3. Remove retired build flags and calls

| v2 | v3 |
| --- | --- |
| `WSL_HIGH_PERF` | Remove. Delivery adapts automatically. |
| `WSL_PRINT_BUFFER_SIZE`, `WSL_MAX_ROW_PACKET_PAYLOAD_SIZE`, `WSL_PRINT_FLUSH_TIME_US`, `WSL_GLOBAL_FLUSH_TIME_MS`, `WSL_CLEANUP_TIME_MS` | Remove. |
| `WEBSERIAL_USE_BROTLI_COMPRESSION` | Remove. The page is served with gzip. |
| `WSL_MAX_WS_CLIENTS` | `WSL_MAX_CLIENTS` |
| `WSL_BUFFER_SIZE` | Same name, new meaning: the bytes kept for sending and history. |
| `setBuffer()` | Deprecated and has no effect. Remove it. |
| `makeBuffer()`, `send()` | Deprecated. Use `print()`, `printf()` or `write()`. |

## 4. Check code that uses these details

- `getConnectionCount()` returns the number of connected browsers instead of `true` or `false`.
- The WebSocket uses the same path as the page, `/webserial` by default, instead of `/wserial`. Update proxy rules that name the old path.
- The WebSocket protocol is new. Custom clients written for v2 must be updated to [protocol v3](docs/protocol-v3.md).

## 5. Reload open terminals

The device serves the terminal page, so uploading the firmware updates both. Reload any page that was open during the update.

## What does not change

- `begin()`, `setAuthentication()`, `onMessage()` and all `Print` methods.
- `loop()`. It is required on RP2040 and RP2350 and harmless elsewhere, so existing calls can stay.

## New in v3

- A redesigned terminal with light and dark themes, timestamps, line numbers, and pause and follow controls.
- Lines printed before a browser connects are replayed as history.
- Printing is safe from any task or core, but not from an interrupt handler.
- `onConnect()` and `onDisconnect()` callbacks.
- `WSL_OVERFLOW_POLICY` selects whether output is dropped or the writer waits when a browser cannot keep up.
