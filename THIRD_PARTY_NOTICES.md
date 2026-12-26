# Third-Party Notices

Project files authored by `hookmt` in this repository are MIT-licensed unless a directory or file states otherwise.

## `components/esp_audio_stack`

Derived from [`n-IA-hane/esphome-audio-stack`](https://github.com/n-IA-hane/esphome-audio-stack) (tag `v2026.10.2`), MIT-licensed (`Copyright (c) 2025 n-IA-hane (meconiotech@gmail.com)`), with local compatibility updates for `ESPHome 2026.12` (`ESP-IDF 6.1.1`, `GCC 15.2`, `espressif/esp_audio_effects 1.4.6`). See [`components/esp_audio_stack/LICENSE`](components/esp_audio_stack/LICENSE).

## Espressif & Upstream IDF Dependencies

ESPHome firmware builds fetch Espressif dependencies through the IDF Component Manager (`esp_afe` via `github://n-IA-hane/esphome-audio-stack@v2026.10.2` and `esp_audio_stack`):

| Component | Used by |
|---|---|
| `espressif/esp_audio_effects` | Rate, bit-depth and channel conversion. |
| `espressif/esp_codec_dev` | Hardware codec control and codec-backed I2S. |
| `espressif/esp-dsp`, `espressif/esp-sr` | Standalone AEC and AFE support. |
| `espressif/gmf_ai_audio` | GMF-backed AFE pipeline fetched by `esp_afe` during build; not vendored in this repository. |

Their upstream licenses and Espressif product-use terms apply.
