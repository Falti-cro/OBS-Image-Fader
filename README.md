# Fader FX

An OBS Studio filter for fading image edges using alpha.

## Modes

### Linear

Enable any combination of the four edges:

- Left
- Right
- Top
- Bottom

Each enabled edge has its own position, length, opacity and curve controls. The edge fades can be combined, including at the corners. A copy-left control is available for copying the left-edge settings.

### Radial

Apply a circular alpha fade using these controls:

- Center X and Center Y
- Radius
- Fade Length
- Opacity
- Curve

The filter changes the source's alpha. It does not create a reflection or add a duplicate image.

## Requirements

- OBS Studio 28.1.2 or newer
- Windows x64

## Installation

The Windows build workflow uploads an installer artifact named **ImageFader-Setup-{version}.exe**. The filename currently retains the installer name from the Build #7 implementation.

Close OBS Studio before installing, then restart OBS.

## Build

The project uses CMake and the OBS Studio plugin API. GitHub Actions builds the Windows x64 installer. GitHub Actions uploads the installer as a workflow artifact.
