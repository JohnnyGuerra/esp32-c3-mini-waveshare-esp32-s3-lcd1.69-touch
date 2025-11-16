# AGENTS.md - AI Agent Development Log

This file tracks significant changes, features, and improvements made to the esp32-c3-mini project by AI agents and human collaborators.

## Project Overview

A demo LVGL 9 Watch project for ESP32 C3 mini with 240×240 touch display development board. The project supports multiple hardware platforms including ESP32, ESP32-S3, and Raspberry Pi Pico variants, and can also be built natively using SDL2 for testing the LVGL UI.

### Supported Hardware
- CrowPanel ESP32 Display-1.28(R) 240×240
- ESP32 C3 Mini 1.28 240×240
- Waveshare S3 1.28 240×240
- Waveshare S3 1.69 240×280
- Waveshare RP2040 1.28 240×240
- Waveshare RP2040 1.69 240×280

---

## Changelog

### 2024-12-18 - Initial Project Creation
**Commit:** `194dd93` - Add Waveshare Pico boards  
**Author:** Felix Biego

#### Major Features Added
- **Multi-platform support**: ESP32 (C3, S3), Raspberry Pi Pico (RP2040), and native SDL2 builds
- **LVGL 9.2.2 integration**: Modern UI framework with hardware acceleration
- **Hardware Abstraction Layer (HAL)**: Separate implementations for ESP32, Pico, and SDL2
- **ChronosESP32 integration**: BLE communication for time sync, notifications, weather, and more

#### Core Applications Implemented

1. **Watchfaces System**
   - Multiple precompiled binary watchfaces (1041, 1167, 1169, 116_2, 174, 2051, 2151, 228, 34_2, 3589, 756_2, 75_2, 79_2)
   - Custom watchface support (b_w_resized, pixel_resized, smart_resized, tix_resized, wfb_resized, kenya, radar, elecrow)
   - Binary to LVGL converter tool (bin2lvgl.jar, bin2lvgl.kt)
   - Preview images and asset management system

2. **Navigation App** (`src/apps/navigation/`)
   - Google Maps navigation instruction display
   - Arrow-based directional indicators
   - Chronos logo integration

3. **Contacts App** (`src/apps/contacts/`)
   - Contact list display
   - Individual contact view
   - SOS contact support

4. **Attitude Indicator** (`src/apps/attitude/`)
   - Artificial horizon display with pitch and roll scales
   - Airport runway visuals
   - Pointer and dial background graphics

5. **PioBot App** (`src/apps/piobot/`)
   - Animated face with movable ears and eyes
   - Logo display integration

6. **QMI8658C IMU Integration** (`src/apps/qmi8658c/`)
   - Gyroscope visualization
   - Sensor data display for Waveshare boards with IMU

#### Games Implemented

1. **Racing Game** (`src/games/racing/`)
   - Multi-color car sprites (green, red, yellow)
   - Scrolling road graphics
   - Touch-based controls

2. **Simon Says** (`src/games/simon/`)
   - Memory pattern game
   - Color-based UI

#### UI Components

- **Settings screens**: Brightness, Timeout, Battery, About
- **Weather display**: Current conditions, 7-day forecast, hourly updates with wind data
- **Notifications**: Icon-based notification system, incoming call alerts, 10-notification history
- **Control panel**: Music control, Find Phone, Bluetooth state, Camera capture
- **QR Code generator**: For contact sharing and links
- **File manager**: Directory navigation, file operations

#### Technical Infrastructure

1. **Build System**
   - PlatformIO configuration for all platforms
   - Custom build scripts (`hardware_build_extra.py`, `sdl2_build_extra.py`)
   - Partition tables for different flash sizes (4MB, 16MB)
   - Pre-built binaries for quick testing (ESP32, Pico, Windows, Mac)

2. **Libraries & Dependencies**
   - LVGL 9.2.2
   - LovyanGFX 1.1.16 (for ESP32 and Pico)
   - ChronosESP32 1.5.0 (BLE communication)
   - Timber 1.0.0 (logging)
   - ArduinoJson 7.1.0
   - FastIMU 1.2.6 (for IMU-equipped boards)
   - RTC 2.4.3 (for ELECROW C3)

3. **Memory Configuration**
   - ESP32 C3: 144KB LVGL memory
   - ESP32 S3: 144KB LVGL memory
   - ESP32 DevKit: 60KB LVGL memory
   - RP2040: 144KB LVGL memory
   - SDL2: 128KB LVGL memory

4. **Features Configuration**
   - QR code support enabled on most platforms
   - Custom face support (can be enabled via build flags)
   - FAT filesystem integration for ESP32
   - Custom tick implementation for real-time updates

#### Asset Management

- 100+ UI images for various functions and apps
- Social media icons (Facebook, Instagram, WhatsApp, Twitter, Telegram, etc.)
- Weather and notification icons
- Background images (forest, lake, mountain, stars)
- LVGL logo variants (black, blue, green, red)
- Custom watchface preview images

#### Known Limitations

- Installable binary watchfaces not yet ported to LVGL 9 (work in progress)
- ESP32 C3 Mini has SRAM limitations affecting some features
- Custom watchfaces require sufficient flash storage space
- FFAT partition recommended for watchface storage

#### Development Tools

- Watchface binary converter (Java/Kotlin)
- SDL2 native simulator for rapid UI development
- Pre-compiled test binaries for multiple platforms
- VSCode integration with recommended extensions

---

## Future Development Notes

### In Progress
- [ ] LVGL 9 port for installable binary watchfaces
- [ ] Improved memory management for ESP32 C3
- [ ] Additional watchface designs

### Planned Features
- Enhanced weather visualizations
- More games and apps
- Improved battery management
- Additional notification types

---

## Development Environment

- **IDE**: VSCode with PlatformIO
- **Framework**: Arduino for ESP32/Pico, Native for SDL2
- **UI Framework**: LVGL 9.2.2
- **Graphics Driver**: LovyanGFX (hardware), SDL2 (native)
- **Version Control**: Git

---

## Contributing

This project welcomes contributions from both human developers and AI agents. When making changes:

1. Update this AGENTS.md file with significant changes
2. Include detailed commit messages
3. Test on target hardware when possible
4. Use SDL2 simulator for rapid UI iteration
5. Document new features and breaking changes

---

## Resources

- [Project Videos](https://github.com/fbiego/esp32-c3-mini?tab=readme-ov-file#videos)
- [ChronosESP32 Website](https://chronos.ke/esp32)
- [LVGL Documentation](https://docs.lvgl.io/)
- [esp32-lvgl-watchface Project](https://github.com/fbiego/esp32-lvgl-watchface)

---

*This file is maintained collaboratively by AI agents and human developers to track the evolution of the project.*
