# Turn your Microcontroller into a USB Webcam – Introducing TinyUVC

Plug a board into your PC and it shows up as a camera. No driver, no
special viewer, no network setup: it just appears in the camera list of
any program that can use a webcam. That is what
[TinyUVC](https://github.com/pschatzmann/TinyUVC) does for an ESP32-S3, a
Raspberry Pi Pico or an STM32.

## Why a webcam?

There are plenty of ways to get pictures from a microcontroller to a PC:
stream JPEGs over WiFi to a web page, push H.264 over UDP, or write files
to an SD card. They all work, but each one needs something on the other
side – a browser tab, an IP address, ffplay with the right parameters, a
card reader.

A **USB Video Class (UVC)** device needs nothing. UVC is the standard that
every USB webcam speaks, and Linux, Windows and macOS have the driver
built in. Once your board speaks it:

- it works with the tools you already have: VLC, ffmpeg, OBS, Cheese,
  guvcview, browser-based video calls, OpenCV scripts…
- there is no WiFi to configure, no IP address to find, and no latency
  from a network stack;
- power and data come over the same cable.

## What can you do with it?

- **A real camera:** an ESP32-S3 camera board with an OV2640/OV5640 becomes
  an MJPEG webcam in a few lines – with several resolutions to choose from.
- **Graphics as video:** render with
  [TinyGPU](https://github.com/pschatzmann/TinyGPU) – 2D drawings, text,
  sprites, 3D wireframes – and watch the result live on the PC. Handy for
  dashboards, visualizing sensor data, or developing a UI before you have a
  display.
- **Play videos:** with
  [arduino-audio-tools](https://github.com/pschatzmann/arduino-audio-tools),
  an MJPEG AVI file on an SD card turns into a webcam picture, at the file's
  own frame rate.
- **Test signals:** a board that sends a known test pattern is a cheap way
  to check video software and capture pipelines.
- **Feed vision pipelines:** OpenCV or any machine-vision tool on the PC can
  read the board like any other camera.

## How easy is it?

This is a complete webcam:

```cpp
#include "TinyUVC.h"

UVCDevice uvc;

void setup() {
  uvc.addResolution(UVCFormat::YUY2, 160, 120, 15);
  uvc.begin();
}

void loop() {
  if (uvc.isReady()) uvc.writeFrame(frame, sizeof(frame), PixelFormat::RGB565_LE);
}
```

With a camera sensor it is just as short:

```cpp
#include "TinyUVC.h"
#include "TinyUVC/TinyCamera.h"

UVCDevice uvc;
UVCCamera camera(uvc);

void setup() {
  camera_config_t cfg = TinyCamera::defaultConfig();
  setPinsXiaoEsp32S3(cfg);
  cfg.pixel_format = PIXFORMAT_JPEG;
  camera.addFrameSize(FRAMESIZE_QVGA);
  camera.addFrameSize(FRAMESIZE_VGA);
  camera.begin(cfg);
}

void loop() { camera.copy(); }
```

The PC chooses the format, resolution and frame rate; TinyUVC tells your
sketch, and `UVCCamera` even reconfigures the sensor when the host switches.

## What makes it different

- **Header only:** one `#include`, nothing to build or configure.
- **Small footprint:** raw frames (RGB565, RGB888, BGR888, grayscale) are
  converted to the webcam format *while they are sent*. There is no second
  frame buffer – the library itself only needs one small USB transfer
  buffer (2 KB at full speed).
- **PSRAM aware:** big frame buffers go to PSRAM automatically where the
  board has it.
- **One code base, several platforms:** ESP32-S2/S3/P4 with the core's
  TinyUSB, and – through one generic TinyUSB layer – RP2040, RP2350 and
  STM32 (plus SAMD and nRF52, untested).
- **Plays well with others:** the webcam shares the USB port with a serial
  port, so you keep your logging and uploads without pressing a button.
- **Tested without hardware:** a CMake build runs the same device code on
  your PC against a simulated USB host that behaves like the Linux
  `uvcvideo` driver. The test suite covers enumeration, negotiation,
  streaming at every packet and payload boundary, format switches and
  stream restarts.

## Honest numbers

The supported microcontrollers (except the ESP32-P4) have full speed USB:
about 1 MB/s. Uncompressed video needs 2 bytes per pixel, so 160x120 runs
at 15 fps, but 320x240 only at about 5 fps. For bigger pictures, use
MJPEG: a camera with a JPEG encoder, or software compression.

What I measured:

- ESP32-S3 with an OV5640: MJPEG at 320x240 and 640x480, 15 fps.
- ESP32-S3 rendering TinyGPU's wireframe cube: 320x240 at 11 fps, 640x480
  at 3 fps – the drawing and the JPEG compression take the time, not USB.
- Raspberry Pi Pico: a one hour soak test – 48,600 frames and 540
  open/close cycles without a single error.

Verified with ffmpeg, VLC, Cheese and guvcview on Linux. Windows and macOS
use the same standard driver, but I have not tested them yet – feedback is
very welcome.

## Get started

1. Install the [TinyUVC](https://github.com/pschatzmann/TinyUVC) library
   (see the installation instructions in the README).
2. Open the `TestPatternWebcam` example, check the board settings in its
   header comment, and upload it.
3. Open the camera on your PC – e.g. `ffplay /dev/video0`, VLC or the
   camera app of your system.

The [wiki](https://github.com/pschatzmann/TinyUVC/wiki) has the details for
each platform, the integrations and the desktop build. TinyUVC is open
source under the Apache 2.0 license.

Have fun – and let me know what you turn into a webcam!
