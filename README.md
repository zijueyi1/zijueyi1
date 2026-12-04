### Hi, I'm Evan Yi

**Embedded Software Engineer (C/C++)** focused on **RTOS, Embedded Linux, MCU firmware (ESP32 / STM32), and deterministic UI/communication architectures**.

My background spans automotive embedded middleware (multicore communication, fault management, RTOS integration, and system-level debugging) alongside open-source firmware architecture, host-side behavioral testing, and reproducible cross-compilation pipelines.

I focus on engineering deliverables that teams can safely maintain after handoff: **clear module contracts, measured flash/RAM budgets, ASan/UBSan host tests, and honest verification boundaries.**

---

### Featured Engineering Repositories

| Project | Stack & Focus | Verified Highlights | CI |
| :--- | :--- | :--- | :--- |
| [**`evse-ble-gateway`**](https://github.com/zijueyi1/evse-ble-gateway) | `ESP32` · `C++17` · `BLE` · `MQTT` · `PlatformIO` | Local EVSE BLE-to-MQTT gateway with Home Assistant discovery and zero vendor cloud. Refactored `main.cpp` **755 → 112 lines** across 10 contract-bounded modules, added mutex-guarded config snapshots & NVS checks (**−48 B RAM / +1.17% flash** net), reproducible `sha256` builds, and **435 ASan/UBSan host checks**. | [![CI](https://github.com/zijueyi1/evse-ble-gateway/actions/workflows/ci.yml/badge.svg)](https://github.com/zijueyi1/evse-ble-gateway/actions/workflows/ci.yml) |
| [**`lvgl-pagekit`**](https://github.com/zijueyi1/lvgl-pagekit) | `C++17` · `LVGL 8.3` · `SDL2` · `ARM Cortex-M4` · `CMake` | Standalone deterministic page-navigation kernel for LVGL. **6-phase** lifecycle machine, **11 `constexpr` / 8 `static_assert`** compile-time bounds, zero-allocator 16 KiB snapshot arena, custom 341-line headless SDL2 simulator, **6 host behavioral suites** (clang++ + UBSan), and **~8.6 KiB** Cortex-M4 `text+data` static archive. | [![CI](https://github.com/zijueyi1/lvgl-pagekit/actions/workflows/ci.yml/badge.svg)](https://github.com/zijueyi1/lvgl-pagekit/actions/workflows/ci.yml) |
| [**`rtsp-from-scratch`**](https://github.com/zijueyi1/rtsp-from-scratch) | `POSIX C11` · `RTSP/TCP` · `RTP/UDP` · `H.264 FU-A` · `CMake` | From-scratch userspace RTSP control server and H.264 RTP packetizer with zero vendor SDK dependencies. Implements DESCRIBE/SETUP/PLAY/PAUSE/TEARDOWN, dynamic SPS/PPS SDP generation, 1,400-byte FU-A fragmentation, **284 unit assertions** (including ASan/UBSan), and **63 s passive playback** + byte-exact `ffmpeg` verification across `debug`/`release`/`asan` presets. | [![CI](https://github.com/zijueyi1/rtsp-from-scratch/actions/workflows/ci.yml/badge.svg)](https://github.com/zijueyi1/rtsp-from-scratch/actions/workflows/ci.yml) |
| [**`autosar-os-port`**](https://github.com/zijueyi1/autosar-os-port) | `C11` · `AUTOSAR CP` · `RTOS Layering` · `CMake` | Layered structural extraction and host-testable C11 core workshop for an Apache-2.0 AUTOSAR CP OS compatibility layer *(not an OS kernel)*. Splits 1,400–1,600-line modules along real seams, lifts OS-independent primitives (`hkos_list`, `hkos_arith`, `hkos_mempool_core`, C11 atomics, container recovery) into **7 host self-test suites (259 checks)**, and statically verifies the 29 target-only NuttX translation units. | [![CI](https://github.com/zijueyi1/autosar-os-port/actions/workflows/ci.yml/badge.svg)](https://github.com/zijueyi1/autosar-os-port/actions/workflows/ci.yml) |

> **Verification note:** Public repositories distinguish clearly between behavior verified via host test suites / simulators / cross-compilation and properties that require target hardware-in-the-loop (HIL) validation.

---

### Core Engineering Focus

- **Firmware & RTOS**: `C` / `C++17`, FreeRTOS, deterministic state machines, static memory & flash budgeting, ESP32 & STM32 bring-up
- **Protocols & Connectivity**: BLE GATT, MQTT / Home Assistant discovery, CAN / CAN-FD, UART / SPI / I2C, local HTTP / WebSocket
- **Embedded UI & Linux**: LVGL architecture & SDL2 host simulation, Linux device drivers, device trees, POSIX userspace tooling, AUTOSAR-aligned modularity
- **Verification & Automation**: Host unit/behavioral testing (`ASan` / `UBSan`), CMake & PlatformIO reproducible builds, GitHub Actions CI, Python / Bash test tooling

---

### Work With Me

Available for focused freelance engineering engagements — firmware refactoring, protocol/driver debugging, LVGL UI architecture, and host-test / CI setup.

- **Upwork**: [Evan Y. on Upwork](https://www.upwork.com/freelancers/~014cf8c6523558d6de)
- **Email**: [evan.xuyi1@gmail.com](mailto:evan.xuyi1@gmail.com)
- **Website**: [zijueyi1.github.io](https://zijueyi1.github.io)
