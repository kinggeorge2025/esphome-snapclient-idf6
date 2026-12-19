# Patched for ESP-IDF 6.x (also still builds on 5.x)
#  - IDF 6 removed the built-in "json" component; cJSON now comes from the
#    espressif/cjson managed component (see idf_component.yml)
#  - IDF 6 "driver" no longer pulls in esp_driver_i2s / esp_driver_gptimer
set(snap_requires libbuffer libmedian esp_wifi esp_timer esp_hw_support)
if(IDF_VERSION_MAJOR LESS 6)
  list(APPEND snap_requires json driver)
else()
  list(APPEND snap_requires esp_driver_i2s esp_driver_gptimer)
endif()

idf_component_register(SRCS "snapcast.c" "player.c"
                       INCLUDE_DIRS "include"
                       REQUIRES ${snap_requires})
