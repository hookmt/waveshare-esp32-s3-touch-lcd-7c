# Waveshare ESP32-S3-Touch-LCD-7C - Smart Home Hub & Voice Satellite

## Steruj domem głosem i dotykiem

7C to przede wszystkim satelita głosowy dla Home Assistanta. Możesz wydawać mu polecenia, by sterować domem i multimediami, oraz słuchać odpowiedzi asystenta.

Duży, wyraźny ekran dotykowy pozwala wygodnie sterować urządzeniami i sprawdzać ich stan. Może zastąpić zegar i stację pogodową, a podczas słuchania muzyki lub radia wyświetlać informacje o odtwarzanej stacji albo utworze.

Wygląd ekranu, dostępne informacje i przyciski możesz dopasować do swojego domu samodzielnie lub z pomocą asystenta AI. Dostępne funkcje zależą od Twojego Home Assistanta, urządzeń, konfiguracji i Twojej wyobraźni.

## Control your home by voice and touch

7C is first and foremost a voice assistant satellite for Home Assistant. You can use spoken commands to control your home and media, and listen to the assistant's replies.

Its large, clear touchscreen makes it easy to control devices and check their status. It can take the place of a clock and weather station, and display information about the radio station or track you are listening to.

You can adapt the screen, information and controls to your home yourself or with help from an AI assistant. Available features depend on your Home Assistant setup, devices, configuration and imagination.

**Zobacz, jak działa 7C / See 7C in action:** [film demonstracyjny / demonstration video (MP4, ok. 43 MB)](https://github.com/hookmt/waveshare-esp32-s3-touch-lcd-7c/releases/download/v1.0.0/7c_touch_spider_demo.mp4). Plik zostanie pobrany / The file will be downloaded.

[![ESPHome](https://img.shields.io/badge/ESPHome-2026.12.2-blue.svg)](https://esphome.io)
[![Hardware](https://img.shields.io/badge/Board-Waveshare%20ESP32--S3--Touch--LCD--7C-orange.svg)](https://www.waveshare.com)
[![Resolution](https://img.shields.io/badge/Display-800x480%20Capacitive%20Touch-brightgreen.svg)]()
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A production-grade, 7-inch **Smart Home Touch Hub and Voice Assistant Endpoint** for **Home Assistant**, powered by the **Waveshare ESP32-S3-Touch-LCD-7C** development board.

![Waveshare 7C Touch Panel](hardware/05_front_assembled_desk.jpg)



---

## Highlights

* **7.0" Capacitive Touch Display (800x480):** High-resolution color dashboard powered by LVGL and ESPHome.
* **Direct Spider Audio Controller:** Live track metadata (artist name and track title), play/pause transport, volume sliders, and radio presets for the room's **Spider** audio streamer via Music Assistant.
* **Acoustic Echo Cancellation (AEC):** Hardware ES7210 dual-microphone processor with custom ring-buffer driver stack (`components/esp_audio_stack`).
* **Dual-Layer Battery Protection:**
  * **Software Safety:** Monitored cell voltage **≤ 3.20 V** triggers an immediate graceful deep-sleep shutdown.
  * **Hardware BMS 1S (3A):** Protects a 2x 18650 parallel pack (1S2P, ~4400 mAh) against short circuits, overcharging (> 4.25V), and deep cell discharge.
  * **Field Endurance:** Delivered **10 hours 35 minutes** of continuous active touchscreen operation on battery alone.
* **Power Efficiency:** Consumes only **~1.5 W** under typical wall power operation.
* **Home Automation Control:** Native tabs for living areas, room scenes, digital flip-clock, and weather updates.
* **What's New in v1.1.0 (Firmware v1.18 / ESPHome 2026.12.2):**
  * **Event-Driven LVGL UI:** Replaced the 1s/5s full-screen polling loop with HA time-sync/minute-boundary clock updates, per-subsystem footer scripts, `80 ms` debounced active-tab refreshes (weather & lighting), and conditional Spider media list updates (only when the Audio tab and selection overlay are open).
  * **ESPHome 2026.12 (`ESP-IDF 6.1.1`) Audio Stack:** Updated `components/esp_audio_stack` (`esp_dl` `stdint.h` compat, `i2s_chan_config_t::id` type portability, and `esp_audio_effects 1.4.6` decimation buffer sizing) plus clean single built-in wake word (`okay_nabu`, easily swappable for custom models like `Hey Luna v3`).

---

## Room Integration & Spider Audio Remote

In this deployment, the **7C Panel** serves as the central bedside touch controller and voice endpoint for the bedroom, directly controlling the **Spider** Hi-Fi audio player:

```text
                         +------------------------------------+
                         |       Home Assistant Server        |
                         |    Dashboard & Music Assistant     |
                         +------------------------------------+
                                    ^              |
               Wi-Fi ESPHome Native |              | Stream Control & Metadata
               Touch Events & State |              | via Music Assistant
                                    v              v
        +----------------------------------+   +-------------------------------+
        |   Waveshare ESP32-S3-Touch-7C    |   |     Spider Hi-Fi Streamer     |
        |   Room Touch Hub & Voice Endpoint|   |   (ESP32-S3 + PCM5102A DAC)   |
        |   - LVGL 800x480 Touch Dashboard |--->   - Squeezelite / Music Assist|
        |   - Dedicated Spider Controller  |   |   - High-fidelity room audio  |
        |   - Hardware AEC Voice endpoint  |   +-------------------------------+
        +----------------------------------+
```

1. **Touch LCD 7C (This Repository):** Central bedside/desk touch hub providing tactile control of lighting, scenes, climate, and the media player.
2. **Spider Audio Streamer:** Dedicated room audio streamer (ESP32-S3 + PCM5102A DAC). The 7C panel acts as Spider's physical remote screen, selecting radio presets, skipping tracks, and displaying live metadata.

> [!TIP]
> In other rooms (such as the Studio or Kitchen), voice interaction is handled by our reflective-display satellites: [waveshare-esp32-s3-rlcd-4.2](https://github.com/hookmt/waveshare-esp32-s3-rlcd-4.2).

---

## Repository Structure

```text
├── LICENSE                              # MIT License (hookmt + upstream esp_audio_stack notice)
├── THIRD_PARTY_NOTICES.md               # Upstream and Espressif component notices
├── components/
│   └── esp_audio_stack/                 # Custom ESPHome audio driver (MIT, derived from n-IA-hane/esphome-audio-stack)
│       └── LICENSE
├── esphome/
│   ├── esp32_s3_touch_lcd_7c.yaml       # Main production firmware configuration
│   └── secrets.yaml.example             # Network credentials template
├── hardware/
│   ├── README.md                        # BMS 1S wiring, power terminals, and battery details
│   └── *.jpg                            # Board layout, connectors, and speakers photos
├── ui/
│   ├── README.md                        # Screen tab breakdown (DOM, AUDIO/SPIDER, OŚWIETLENIE)
│   └── *.svg                            # Vector source designs for all dashboard screens
└── README.md
```

---

## 🇵🇱 Dokumentacja i opis projektu (PL)

### Główne cechy
* **Dotykowy ekran 7.0" (800×480):** pojemnościowy panel dotykowy pracujący pod kontrolą biblioteki LVGL w ESPHome, wyświetlający zegar klapkowy, aktualną pogodę, oświetlenie i strefę audio.
* **Ekranowy pilot odtwarzacza Spider:** dedykowany widok `AUDIO (SPIDER)` umożliwia bezpośrednie sterowanie domowym odtwarzaczem muzycznym **Spider** (Music Assistant): wybór stacji radiowych, zmiana utworów, podgląd tekstu wykonawcy i tytułu oraz płynna regulacja głośności (wyświetlanie wyłącznie metadanych tekstowych, celowo bez renderowania okładek albumów).
* **Tor audio z kasowaniem echa (AEC):** sprzętowy procesor ES7210 z dwoma mikrofonami analogowymi i dedykowany komponent `esp_audio_stack`, zapobiegający kolizjom buforów I2S podczas jednoczesnego nasłuchu i odtwarzania.
* **Podwójna ochrona zasilania (BMS 1S + Deep Sleep 3.2V):**
  * **Ochrona programowa:** przy spadku napięcia do **≤ 3,20 V** ESPHome natychmiast wyłącza podświetlenie, przetwornicę LCD i usypia procesor (deep sleep), chroniąc ogniwa przed degradacją.
  * **Ochrona sprzętowa:** moduł BMS 1S (3A) zabezpiecza koszyk 2x 18650 (układ 1S2P, ~4400 mAh) przed zwarciem i przeładowaniem.
  * **Wynik testu poligonowego:** panel przepracował nieprzerwanie **10 godzin i 35 minut** na zasilaniu bateryjnym przy normalnym, aktywnym użytkowaniu. Średni pobór mocy z sieci to zaledwie **~1,5 W**.
* **Nowości w wydaniu `v1.1.0` (firmware `v1.18`, `ESPHome 2026.12.2`):** zastąpiono odpytywanie interfejsu co 1 s / 5 s odświeżaniem zdarzeniowym (zegar na zmianę minuty, rozdzielone skrypty stopki, odświeżanie aktywnej karty pogody/świateł z debouncem `80 ms`, odświeżanie listy Spider tylko gdy jest otwarta), dodano pojedynczy wbudowany model wybudzania (`okay_nabu`, z możliwością podmiany np. na `Hey Luna v3`) oraz poprawki zgodności `components/esp_audio_stack` dla `ESPHome 2026.12` (`ESP-IDF 6.1.1`, `esp_audio_effects 1.4.6`).

### 🤖 Dostosowanie do Twojego systemu z pomocą AI (AI-First Customization)
Udostępniony plik YAML bazuje na działającej konfiguracji `v1.18` autora (sprawdzonej fizycznie na panelu 7C w `ESPHome 2026.12.2`), zanonimizowanej przez `substitutions` i wbudowany model `okay_nabu` (publiczny wariant z `okay_nabu` zweryfikowano statycznie bez osobnego flashowania). Plik jest dostosowany do systemu autora (nazwy encji, stref, odtwarzacza Spider i struktura `secrets.yaml`), więc przed wgraniem należy dopasować go do własnej instalacji.

Jeśli chcesz go zrozumieć i szybko dostosować do Twojego systemu Home Assistant, nie musisz ręcznie analizować setek linii kodu. Skopiuj poniższy prompt i wklej go razem z plikiem `esphome/esp32_s3_touch_lcd_7c.yaml` do swojego asystenta AI (ChatGPT, Claude, Cursor, Antigravity):

> **Prompt dla Twojego Agenta / Czatu AI:**
> "Wklejam działający, kompletny plik konfiguracyjny ESPHome. Jest on skonfigurowany pod system autora. Pomóż mi dostosować go do mojego systemu Home Assistant:
> 1. Wyjaśnij mi krótko strukturę pliku i wskaż miejsca wymagające zmian pod mój dom (dostęp do Wi-Fi, odwołania do mojego secrets.yaml, czułość wake worda, diody LED / ekran LVGL, encje odtwarzacza Spider).
> 2. Jeśli masz dostęp do mojego Home Assistanta przez serwer MCP, przejrzyj moje encje i dopasuj nazwy głośników, powiadomień oraz pokoi bezpośrednio do mojej instalacji.
> 3. Wskaż potrzebne skrypty, helpery i inne zależności Home Assistanta. Jeśli czegoś nie wiesz, zapytaj mnie, nie zgaduj. Pomóż mi je dostosować lub przygotować.
> 4. Zwróć mi czysty plik YAML i opisz, jak sprawdzić go przed wgraniem oraz czego nie udało się zweryfikować."

---

## Quick Start

### 1. Wi-Fi Configuration
Copy `esphome/secrets.yaml.example` to `esphome/secrets.yaml`:
```bash
cp esphome/secrets.yaml.example esphome/secrets.yaml
```
Enter your home network credentials.

### 2. Compile & Upload
```bash
esphome run esphome/esp32_s3_touch_lcd_7c.yaml
```

### 3. Tailoring to Your Home Assistant using AI (AI-First Customization)
The provided YAML file is based on the author's production `v1.18` configuration (verified on the physical 7C panel in `ESPHome 2026.12.2`), sanitized for public use with `substitutions` and the built-in `okay_nabu` wake word (the public `okay_nabu` adaptation was verified statically without separate hardware re-flashing). It references the author's example Home Assistant entity names, Spider media player controls, and `secrets.yaml` keys, which you should adapt to your installation before flashing.

If you want to understand it and adapt it to your own Home Assistant instance, you do not need to manually parse hundreds of lines of code. Simply copy the prompt below and paste it along with `esphome/esp32_s3_touch_lcd_7c.yaml` into your AI assistant (ChatGPT, Claude, Cursor, or Antigravity):

> **Prompt for your AI Agent / Chat:**
> "I am providing a complete, working ESPHome configuration file tailored to the author's setup. Please help me adapt it to my own Home Assistant environment:
> 1. Briefly explain the key blocks and highlight what needs to be adjusted for my home (Wi-Fi credentials, secrets.yaml mapping, wake-word sensitivity, LVGL touch controls, Spider media player entities).
> 2. If you have MCP access to my Home Assistant, inspect my entities and automatically align media player names, notify services, and area names to match my setup.
> 3. Identify required Home Assistant scripts, helpers, and other dependencies. If anything is unclear, ask me instead of guessing. Help me adapt or prepare them.
> 4. Provide a clean YAML file and explain how to validate it before flashing, including anything you could not verify."

---

## License & Attribution

Designed and maintained by **hookmt** ([GitHub](https://github.com/hookmt)).
Open-source under the [MIT License](LICENSE).
Audio stack driver in `components/esp_audio_stack` is derived from [`n-IA-hane/esphome-audio-stack`](https://github.com/n-IA-hane/esphome-audio-stack) (MIT License; see [`components/esp_audio_stack/LICENSE`](components/esp_audio_stack/LICENSE) and [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md)).
