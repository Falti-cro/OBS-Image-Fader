# ImageFader – Advanced Edge Fading Filter for OBS Studio

ImageFader adds smooth, customizable fading areas to images, videos, and other visual sources in OBS Studio. It gradually fades the original content towards one or more edges, allowing it to blend seamlessly into the background or surrounding elements.

## Requirements

- OBS Studio **28.1.2** or newer
- Windows x64 build (initial CI target)

## Build

The GitHub Actions workflow checks out the OBS 28.1.2 source tree and caches the OBS SDK build and dependencies. Subsequent plugin builds reuse those cached components.

Local Windows build:

```powershell
git clone --recurse-submodules https://github.com/obsproject/obs-studio.git obs-sdk
git -C obs-sdk checkout 28.1.2
# Build the OBS SDK using obs-sdk/CI/build-windows.ps1 first.
cmake -S . -B build-plugin -A x64 -DOBS_SDK_ROOT="$PWD/obs-sdk"
cmake --build build-plugin --config Release
```

## Version

0.0.1 — initial implementation.
