# Changes vs upstream

Base:
- ESPHome component: luar123/esphome @ branch `snapclient` (a3bd76c)
- lightsnapcast: CarlosDerSeher/snapclient @ 1adc5245012160c3c4eb312c962c7dc18b17231e

## idf_components/lightsnapcast (patched copy)
| Change | Why |
|---|---|
| `CMakeLists.txt`: drop `json` on IDF >= 6, add `espressif/cjson` via `idf_component.yml` | IDF 6.0 removed the built-in `json` component |
| `CMakeLists.txt`: require `esp_driver_i2s`, `esp_driver_gptimer` instead of `driver` on IDF >= 6 | IDF 6 `driver` no longer re-exports these |
| `include/player.h`: `typedef int i2s_port_t` on IDF >= 6 | IDF 6 removed the `i2s_port_t` enum |
| `player.c`: fallback `#define MALLOC_CAP_EXEC 0` if undefined | IDF 6 leaves it undefined when memory protection is on (default on S3) |
| `player.c`: use APLL as I2S clock source on chips that have one (P4, ESP32), even in sample-insertion mode | `I2S_CLK_SRC_DEFAULT` on the P4 is the 40 MHz XTAL (or PLL_F160M on rev3), which can't divide cleanly to 12.288 MHz MCLK, causing drift and hard resyncs every ~2.4 s |

All changes are version-guarded and still build on IDF 5.x.

| `player.c`: E/W/I log lines forwarded to the ESPHome logger (tag `snapclient.player`) | player diagnostics (RESYNCING HARD, initial sync age, I2S setup) visible in the wireless log |

| `player.c`: DMA frame count 112 instead of 100 on cache-line-aligned chips (P4) | IDF rounds each I2S DMA buffer up to a cache line (100 -> 112 frames on P4), which the sync math doesn't know about: constant ~5.3 ms offset and a hard resync every ~2.4 s |


| `player.c`: player task stack 2.5 KB -> 6 KB | needed for the ESPHome log forwarding; 2.5 KB overflowed and corrupted the heap |

## idf_components/dsp_processor (patched copy)
| Change | Why |
|---|---|
| Stereo volume: convert float to signed int before packing | casting a negative float straight to `uint32_t` is undefined; on RISC-V (ESP32-P4) it saturates to 0, half-wave-rectifying the audio (heavy distortion at any volume < 100%) |
| EQ/filter flows: mask `valint` to 16 bits before combining | sign extension of negative samples corrupted the other channel |

## components/snapclient
| Change | Why |
|---|---|
| `lightsnapcast` and `dsp_processor` pulled from this repo (`SNAPCLIENT_IDF6_REPO`) | uses the patched copies above |
| `decoder.cpp`: add `snap_esphome_log()` used by player.c log forwarding | see above |
| `snapclient.cpp/.h`: suspend the Snapcast network task in `on_shutdown()` | avoids a task-watchdog crash in lwIP when the network is torn down for an OTA reboot |
| `decoder.cpp`: 1 s back-off before each reconnect attempt | a failed/refused connection looped with no delay, starving the idle task (task watchdog crash in the reconnect path) |
| `hostname` no longer defaults to `0` | current ESPHome validates defaults; `0` fails `cv.domain`. Omit `hostname` to use mDNS |

libbuffer, libmedian, opus, flac, ui_http_server are still pulled unchanged from upstream at the pinned commit.

## Verified
- Every IDF API used by lightsnapcast / dsp_processor / ui_http_server / the ESPHome glue checked against ESP-IDF v6.1.1 headers and the 6.0/6.1 migration guides
- opus, flac, libbuffer, libmedian syntax-checked in C23 mode (IDF 6 compiles C as gnu23)
- `esphome config` + `esphome compile --only-generate` pass on ESPHome 2026.12.1
- NOT verified: full xtensa compile/link and on-device playback
