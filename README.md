# TinyUVC

[![Arduino Library](https://img.shields.io/badge/Arduino-Library-blue.svg)](https://www.arduino.cc/reference/en/libraries/)
[![CMake](https://img.shields.io/badge/CMake-Supported-blue.svg)](https://github.com/pschatzmann/TinyUVC/blob/main/CMakeLists.txt)
[![License: Apache](https://img.shields.io/badge/License-Apache-yellow.svg)](https://opensource.org/licenses/Apache-2.0)

## Introduction

TinyUVC is a header-only C++ **USB Video Class (UVC)** device library for
Arduino. It turns an ESP32-S2/S3/P4, a Raspberry Pi Pico (RP2040/RP2350) or
an STM32 into a **USB webcam** that Linux, Windows and macOS use without any
driver.

## Features

- Header only: `#include "TinyUVC.h"`.
- MJPEG and/or uncompressed YUY2, several resolutions and frame rates. The
  host picks, your sketch is told.
- Frames in RGB565, RGB888, BGR888 or grayscale are converted to YUY2 while
  they are sent.
- Integrations: [TinyCamera](https://github.com/pschatzmann/TinyCamera) (camera
  sensors), [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools)
  (video encoders and demuxers) and [TinyGPU](https://github.com/pschatzmann/TinyGPU)
  (graphics rendered as video).
- Desktop build with CMake and a simulated USB host.

See [Supported platforms](https://github.com/pschatzmann/TinyUVC/wiki/Platforms)
for board settings and test status, and
[Limitations](https://github.com/pschatzmann/TinyUVC/wiki/Limitations).

## Dependencies

- **Arduino IDE** (or `arduino-cli`) and the board core: **esp32** for
  ESP32-S2/S3/P4, **rp2040** (arduino-pico) for RP2040/RP2350, or
  **STM32duino** for STM32.
- **Adafruit TinyUSB Library**: required for STM32; RP2040 and other
  non-ESP32 boards use it as their USB stack.
- Optional, only for the examples or integrations that use them:
  - [TinyCamera](https://github.com/pschatzmann/TinyCamera): camera sensors.
  - [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools)
    and FreeRTOS: video classes.
  - [TinyJPEG](https://github.com/pschatzmann/TinyJPEG): JPEG encoder on
    boards without one.
  - [TinyGPU](https://github.com/pschatzmann/TinyGPU): graphics rendered as
    video.
- **Desktop build:** CMake 3.16 or newer and a C++17 compiler.

Depending on the scenario, further libraries are required. Each example lists
its exact requirements in the comment at the top of its file.

## Installation in Arduino

You can download the library as zip and call include Library -> zip library. Or you can git clone this project into the Arduino libraries folder e.g. with

```
cd  ~/Documents/Arduino/libraries
git clone https://github.com/pschatzmann/TinyUVC.git
```

I recommend to use git because you can easily update to the latest version just by executing the ```git pull``` command in the project folder.

Then add `#include "TinyUVC.h"` to your sketch. See the [usage guide](https://github.com/pschatzmann/TinyUVC/wiki/Usage).

For desktop builds with CMake, see [Desktop build and tests](https://github.com/pschatzmann/TinyUVC/wiki/Desktop).

## Examples

| Example | Hardware | Main dependency |
|---------|----------|-----------------|
| TestPatternWebcam | Any supported board, no camera | none |
| ESP32CameraWebcam | ESP32-S3 camera board | TinyCamera |
| RP2040CameraWebcam | RP2040/RP2350 with OV7670 or OV2640 | TinyCamera |
| STM32CameraWebcam | WeAct STM32H750 with OV7725 | TinyCamera, Adafruit TinyUSB |
| TinyGPUWireframeWebcam | ESP32-S3 or RP2040/RP2350 | TinyGPU, TinyJPEG |
| AudioToolsJpegWebcam | ESP32-S3 or RP2040/RP2350 | arduino-audio-tools, TinyJPEG, FreeRTOS |
| AudioToolsAviWebcam | ESP32-S3 or RP2040/RP2350 with SD card | arduino-audio-tools, FreeRTOS |
| desktop/webcam_simulation | Linux, macOS or Windows | TinyCamera, CMake |

Start with **TestPatternWebcam**: it needs no camera and shows whether the
board and the host work together.

## Documentation

- [Usage](https://github.com/pschatzmann/TinyUVC/wiki/Usage): plain frames,
  TinyCamera, arduino-audio-tools, and the examples
- [Supported platforms](https://github.com/pschatzmann/TinyUVC/wiki/Platforms):
  board settings, tested hardware, and USB bandwidth
- [Configuration](https://github.com/pschatzmann/TinyUVC/wiki/Configuration):
  compile-time settings
- [Desktop build and tests](https://github.com/pschatzmann/TinyUVC/wiki/Desktop):
  CMake, the simulated USB host, and what it checks
- [Limitations](https://github.com/pschatzmann/TinyUVC/wiki/Limitations): what
  is not supported
- [API reference](https://pschatzmann.github.io/TinyUVC/namespaces.html):
  Doxygen Class Documentation
- [License](LICENSE): Apache 2.0; the
  [License notes](https://github.com/pschatzmann/TinyUVC/wiki/License) cover
  TinyUSB and the GPLv3 integrations
