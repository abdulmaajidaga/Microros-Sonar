# micro-ROS Sonar (ESP32-S3)

This repo is a PlatformIO project for an ESP32-S3 dev kit that reads an ultrasonic/sonar distance sensor over a UART-style protocol and prints the distance in millimeters over the USB serial monitor. The setup is ready for micro-ROS integration and includes common sonar-related libraries in `platformio.ini`.

## What it does

- Sends a command byte (`0x55`) to the sonar module.
- Reads a 4‑byte response frame starting with `0xFF`.
- Validates a simple checksum.
- Converts the two payload bytes into a millimeter distance and prints it to the serial console.

## Hardware assumptions

- **Board:** `esp32-s3-devkitm-1`
- **Sensor:** UART-style ultrasonic/sonar module that returns a 4‑byte frame starting with `0xFF`.
- **Serial pins (SoftwareSerial):**
  - RX: GPIO 7
  - TX: GPIO 8

If your board wiring uses different pins, update the constructor in `src/main.cpp`.

## Project layout

- `src/main.cpp` — main firmware sketch
- `platformio.ini` — PlatformIO configuration and dependencies
- `lib/`, `include/`, `test/` — standard PlatformIO folders

## Build and upload

Use PlatformIO to build, upload, and open the serial monitor. Example commands:

```bash
pio run
pio run -t upload
pio device monitor -b 115200
```

## Dependencies

Declared in `platformio.ini`:

- `micro_ros_platformio` (for micro-ROS support)
- `NewPing` (not currently used in code)
- `EspSoftwareSerial`

## Notes

- The loop delays (`delay(100)` and `delay(4)`) match the current frame timing. If you change sensors or baud rates, adjust as needed.
- The current sketch prints distance in **millimeters**.
