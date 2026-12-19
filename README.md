# esphome-snapclient-idf6

ESPHome Snapcast client (luar123's `snapclient` component) ported to ESP-IDF 6.x / ESPHome 2026.12+.
See CHANGES.md for exactly what was changed and why.

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/YOUR_GITHUB_USER/esphome-snapclient-idf6
      ref: main
    components: [ snapclient ]
    refresh: 0s
```

Note: snapclient drives the I2S bus directly. It cannot share its DAC/dout pin with an
`i2s_audio` speaker / speaker media_player on the same device.

License: GPLv3 (upstream snapclient). ESPHome component code under ESPHome's license.
