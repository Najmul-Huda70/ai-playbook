# IoT & Embedded Context — ESP32 & Arduino

Use this system context when writing or debugging firmware for ESP32 or Arduino.

## Stack & Hardware
- **Platforms:** ESP32, Arduino (C / C++).
- **Communication:** UART/Serial, I2C, SPI, Wi-Fi, HTTP/REST, MQTT.

## Firmware & Coding Rules
- **Non-Blocking Timing:** Prefer `millis()` state machines over `delay()` in `loop()` so sensors, networking, and UI remain responsive.
- **Memory Safety:** Avoid dynamic heap allocation (`String` concatenation, `new`/`malloc` in loops) on constrained MCUs; prefer fixed-size `char` buffers (`snprintf`) and `const` / `PROGMEM` where applicable.
- **Interrupts (ISR):** Keep ISRs minimal, mark shared variables `volatile`, and use `IRAM_ATTR` on ESP32 ISRs. Defer heavy work (Serial prints, Wi-Fi, I2C) to `loop()` or a FreeRTOS task.
- **Pin & Power Hygiene:** Document pin mappings at the top of the file, respect 3.3V logic levels on ESP32, and handle Wi-Fi/MQTT reconnects gracefully without blocking indefinitely.

## Debugging & Output
- Suggest concrete `Serial.begin` diagnostic prints, logic/multimeter checks, and pin-conflict checks (boot-strapping pins, ADC2 vs Wi-Fi on ESP32).
