# Fader FX

Fader FX is an OBS Studio video filter that applies configurable alpha fades to a source.

## Fade modes

- **Linear Fade:** independently enable fades on the left, right, top, and bottom edges. Each edge has position, length, opacity, and curve controls.
- **Radial Fade:** configure the center, radius, length, opacity, and curve to create an outward radial fade.

The filter uses an OBS effect shader and renders directly through OBS. It does not use a browser or WebView.

## Build

The GitHub Actions workflow builds the Windows x64 plugin against OBS Studio 28.1.2 and packages it with Inno Setup.

The installed plugin consists of `obs-fader-fx.dll`, the `fader-fx.effect` shader, and the `en-US.ini` locale file.
