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

Download the latest installer from [GitHub Releases](https://github.com/Falti-cro/obs-fader-fx/releases):

**Fader-FX-Setup-vX.Y.Z.exe**

Close OBS Studio before installing, then restart OBS.

## Build

The project uses CMake and the OBS Studio plugin API. GitHub Actions builds the Windows x64 installer. Tagged versions (vX.Y.Z) are published as GitHub Releases.
