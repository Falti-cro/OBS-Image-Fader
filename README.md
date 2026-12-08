# ImageFader – Edge Fading Filter for OBS Studio

ImageFader applies alpha fades directly to the original video source. It does not create a reflection, duplicate the image, or expand the source canvas.

## Features

### Linear Fade
- Enable any combination of Left, Right, Top, and Bottom.
- Shared Fade Position, Fade Length, Fade Opacity, and Fade Curve controls apply to all enabled sides.
- Multiple sides combine naturally, including at corners.

### Radial Fade
- Circular fade from a configurable centre.
- Adjustable Center X/Y, Radius, Fade Length, Opacity, and Curve.

## Requirements

- OBS Studio **28.1.2** or newer
- Windows x64 build (initial CI target)

## Build

The GitHub Actions workflow checks out the OBS 28.1.2 source tree and caches the OBS SDK build and dependencies.

Local Windows build:

```powershell
git clone --recurse-submodules https://github.com/obsproject/obs-studio.git obs-sdk
git -C obs-sdk checkout 28.1.2
# Build the OBS SDK using obs-sdk/CI/build-windows.ps1 first.
cmake -S . -B build-plugin -A x64 -DOBS_SDK_ROOT="$PWD/obs-sdk"
cmake --build build-plugin --config Release
```

## Initial implementation

Version 0.1.0 — linear and radial alpha fading.
