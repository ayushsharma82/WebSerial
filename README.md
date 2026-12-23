<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/banner-dark.png">
    <img src="docs/banner-light.png" alt="WebSerial: remote terminal for wireless microcontrollers" width="1200">
  </picture>
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/ayushsharma82/WebSerial.svg?style=for-the-badge" alt="Last commit" />
  &nbsp;
  <img src="https://img.shields.io/github/actions/workflow/status/ayushsharma82/WebSerial/ci.yml?branch=master&style=for-the-badge" alt="CI status" />
  &nbsp;
  <img src="https://img.shields.io/github/license/ayushsharma82/WebSerial.svg?style=for-the-badge" alt="License" />
</p>

**WebSerial** is a remote terminal for ESP32, ESP8266, RP2040 and RP2350 boards. Your firmware prints to it as it prints to `Serial`, and you read the output and send commands from any browser on the same network. The microcontroller serves the terminal itself, so there is no cable, app or cloud service.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/overview-dark.png">
    <img src="docs/overview-light.png" alt="WebSerial terminal showing live device logs" width="1200">
  </picture>
</p>

> [!IMPORTANT]
> **Upgrading from v2?** v3 changes the dependencies, some build flags and one callback detail. Read [MIGRATION.md](MIGRATION.md) first.

## Features

- **Familiar API:** `print()`, `println()`, `printf()` and `write()` work as they do on `Serial`.
- **Two-way:** commands typed in the browser reach a callback in your firmware.
- **History:** lines printed before a browser connects, including during boot, are replayed when it does.
- **Timestamps:** each line shows when the device wrote it, to the millisecond, with no RTC or NTP.
- **Pause and follow:** hold the view while new lines keep arriving, then return to the latest one.
- **Reliable delivery:** output is batched to suit each connection. If a browser cannot keep up, the terminal shows how many lines were dropped.
- **Task-safe:** print from any task or core without mixing lines. Do not print from an interrupt handler.
- **Authentication:** protect the terminal with a username and password.
- **Light and dark themes**, on desktop and phone.

## Supported hardware

| Platform | Requires |
| --- | --- |
| **ESP32 family with Wi-Fi** | Arduino core v3 or later |
| **ESP8266** | Arduino core v3.1.2 or later |
| **RP2040 with Wi-Fi** (Raspberry Pi Pico W) | [arduino-pico](https://github.com/earlephilhower/arduino-pico) |
| **RP2350 with Wi-Fi** (Raspberry Pi Pico 2 W) | [arduino-pico](https://github.com/earlephilhower/arduino-pico) |

## Installation

| Dependency | ESP32 | ESP8266 | RP2040 / RP2350 |
| --- | --- | --- | --- |
| [ESPAsyncWebServer](https://github.com/ESP32Async/ESPAsyncWebServer) v3.12.1 or later | Required | Required | Required |
| [AsyncTCP](https://github.com/ESP32Async/AsyncTCP) v3.5.0 or later | Required | - | - |
| [ESPAsyncTCP](https://github.com/ESP32Async/ESPAsyncTCP) v2.0.0 or later | - | Required | - |
| [RPAsyncTCP](https://github.com/ayushsharma82/RPAsyncTCP) v1.3.2 or later | - | - | Required |

**Arduino IDE:** open the Library Manager, search for "WebSerial" and install it, then install the dependencies for your board.

**PlatformIO:** add the library to `platformio.ini`. If the project already has a `.pio/libdeps` folder, delete it before you build.

```ini
lib_deps = ayushsharma82/WebSerial@^3.0.0
lib_compat_mode = strict   ; install only the dependencies of your platform
```

On ESP32, use a platform that provides Arduino core v3, such as [pioarduino](https://github.com/pioarduino/platform-espressif32).

## Quick start

This sketch is for ESP32. The [examples](examples) include the headers for every supported board.

```cpp
#include <WiFi.h>
#include <AsyncTCP.h>
#include <ESPAsyncWebServer.h>
#include <WebSerial.h>

AsyncWebServer server(80);

void setup() {
  WiFi.begin("ssid", "password");
  while (WiFi.status() != WL_CONNECTED) delay(100);

  // Commands typed in the browser
  WebSerial.onMessage([](const String& msg) {
    if (msg == "uptime") WebSerial.printf("Uptime: %lu s\n", millis() / 1000);
    else WebSerial.println("Unknown command: " + msg);
  });

  WebSerial.begin(&server);   // http://<device-ip>/webserial
  server.begin();
}

void loop() {
  static uint32_t last = 0;
  if (millis() - last > 2000) {
    last = millis();
    WebSerial.printf("Free heap: %u bytes\n", ESP.getFreeHeap());
  }
  WebSerial.loop();           // required on RP2040 and RP2350, harmless elsewhere
}
```

## Configuration

The defaults suit most projects. Change them with build flags, for example `-D WSL_BUFFER_SIZE=16384`.

| Flag | Default | Purpose |
| --- | --- | --- |
| `WSL_BUFFER_SIZE` | `8192` (ESP8266 `2048`, RP2040 and RP2350 `4096`) | Bytes of output kept for sending and history |
| `WSL_OVERFLOW_POLICY` | `WSL_OVERFLOW_DROP` | When the buffer is full: drop the oldest lines, or `WSL_OVERFLOW_BLOCK` to make the writer wait |
| `WSL_BLOCK_TIMEOUT_MS` | `1000` | Longest wait with `WSL_OVERFLOW_BLOCK` |
| `WSL_MAX_LINE` | `256` | Longest line in bytes; longer lines are split |
| `WSL_MAX_CLIENTS` | `4` | Browsers connected at the same time |
| `WSL_MAX_INPUT` | `512` | Longest command accepted from a browser, in bytes |

Every option is described in [`src/core/wsl_config.h`](src/core/wsl_config.h).

## Documentation

Guides and the API reference are at **[docs.softt.io/docs/webserial](https://docs.softt.io/docs/webserial)**. The messages between device and browser are specified in [`docs/protocol-v3.md`](docs/protocol-v3.md).

## WebSerial Pro

[WebSerial Pro](https://store.softt.io/products/webserial-pro) is the commercial edition. It adds:

- Log levels, with search and filters in the terminal
- Export as text, JSON or CSV
- Your own logo, title and device ID
- Read-only mode, controlled from firmware
- A choice of console fonts
- The source code of the terminal interface
- A commercial license for closed-source products

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/pro-overview-dark.png">
    <img src="docs/pro-overview-light.png" alt="WebSerial Pro terminal with log levels, search and filters" width="1200">
  </picture>
</p>

## Building a product with WebSerial?

<a href="https://softt.io/contact?utm_source=github&utm_medium=readme&utm_campaign=webserial-oss" target="_blank"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/softt-engineering-dark.svg"><img src=".github/softt-engineering-light.svg" alt="SOFTT Engineering: shipping a product with WebSerial? Book a free engineering review." width="100%"></picture></a>

WebSerial is built and maintained by [SOFTT](https://softt.io/?utm_source=github&utm_medium=readme&utm_campaign=webserial-oss), an IoT product studio. When the library is one piece of something bigger, the same engineers can design the rest of it, from the electronics and firmware to the cloud dashboard and mobile app, and take it from first brief to pilot run at a fixed price. Start with a **[free 30-minute engineering review](https://softt.io/contact?utm_source=github&utm_medium=readme&utm_campaign=webserial-oss)**, see **[products we've shipped](https://softt.io/portfolio?utm_source=github&utm_medium=readme&utm_campaign=webserial-oss)**, or write to **[hello@softt.io](mailto:hello@softt.io)**.

## Contributing

Bug reports and pull requests are welcome. To report a problem or suggest a feature, open an [issue](https://github.com/ayushsharma82/WebSerial/issues). To run the unit tests on your computer, use `pio test -e native`.

## License

WebSerial is licensed under the GNU Affero General Public License v3.0 ([AGPL-3.0](LICENSE)). For products that cannot meet its terms, [WebSerial Pro](https://store.softt.io/products/webserial-pro) is available under the SOFTT Commercial License 1.4.
