# RAW//DAW
A browser-based beat-making workstation built with Web Audio API.

## Features
- 16-step pattern sequencer with kick, snare, hi-hat and bass synth
- Browser-native synth voices and built-in delay/reverb/filter
- Import audio samples supported by the browser's audio decoder
- Local project autosave and JSON project import/export
- Offline WAV rendering of the sequenced pattern
- Responsive layout for desktop and mobile

## Run locally
Open `index.html` in a modern Chromium-based browser. For best results, serve the folder over localhost or GitHub Pages.

## Important plugin compatibility note
Browsers cannot directly load arbitrary native VST2/VST3 binaries. The Plugin Bay currently contains native Web Audio modules, not VST wrappers. Real VST hosting requires a separate desktop host/bridge (for example, a JUCE-based application) and cannot be enabled by a static GitHub Pages website alone.

## Deployment
This repository is named `RawSoundsBRTS.github.io`. GitHub Pages should serve the default branch at:
https://teste-beats.github.io/RawSoundsBRTS.github.io/
