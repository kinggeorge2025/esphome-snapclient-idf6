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

All changes are version-guarded and still build on IDF 5.x.

## components/snapclient
| Change | Why |
|---|---|
| `lightsnapcast` pulled from this repo (`SNAPCLIENT_IDF6_REPO`) | uses the patched copy above |
| `hostname` no longer defaults to `0` | current ESPHome validates defaults; `0` fails `cv.domain`. Omit `hostname` to use mDNS |

libbuffer, libmedian, opus, flac, dsp_processor, ui_http_server are still pulled unchanged from upstream at the pinned commit.

## Verified
- Every IDF API used by lightsnapcast / dsp_processor / ui_http_server / the ESPHome glue checked against ESP-IDF v6.1.1 headers and the 6.0/6.1 migration guides
- opus, flac, libbuffer, libmedian syntax-checked in C23 mode (IDF 6 compiles C as gnu23)
- `esphome config` + `esphome compile --only-generate` pass on ESPHome 2026.12.1
- NOT verified: full xtensa compile/link and on-device playback
