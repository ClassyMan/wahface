# wahface

Mouth-controlled VST3/CLAP guitar plugin. Aim a webcam at your face
and the plugin turns mouth gestures into audio effects:

* **WAH** -- mouth open / close sweeps a resonant bandpass filter
  (two voicings: Vocal / Bright). The original face-wah pedal mode.
* **VOX** -- mouth shape (jaw drop + lip spread + lip protrusion)
  drives a Klatt three-formant cascade vocal-tract emulator.
  Articulate vowels through the chord and the formants follow.
  Includes adaptive coarticulation smoothing (One-Euro filter)
  and a built-in IPA vowel chart with live cursor.
* **PLO** -- press your lips together to mute the audio (plosive
  gate). 5 ms attack, 30 ms release.
* **STANK** -- puff your cheeks (or pull an Elvis-sneer with the
  brows down) to engage a pitch-shifted octave below. The puff-vs-
  sneer ratio drives a dark/bright tone control on the wet octave.

Drive (pre-WAH soft saturation) and Buzz (pre-VOX glottal source)
live on a second row of the UI strip for live tonal shaping.

## Download

**Latest release:**
[v0.5.0](https://github.com/ClassyMan/wahface/releases/latest)

* Linux x86_64: `facewah-linux-x86_64.zip`
* macOS arm64 (Apple Silicon): `facewah-macos-arm64.zip`

## Install

### Linux

```bash
unzip facewah-linux-x86_64.zip
mkdir -p ~/.vst3 ~/.clap
mv FaceWah.vst3 ~/.vst3/
mv FaceWah.clap ~/.clap/
```

### macOS (Apple Silicon)

```bash
unzip facewah-macos-arm64.zip
mkdir -p ~/Library/Audio/Plug-Ins/VST3 ~/Library/Audio/Plug-Ins/CLAP
mv FaceWah.vst3 ~/Library/Audio/Plug-Ins/VST3/
mv FaceWah.clap ~/Library/Audio/Plug-Ins/CLAP/
```

First-launch: macOS Gatekeeper blocks the unsigned bundle. Right-
click `FaceWah.vst3` (or `.clap`) in Finder -> Open, accept the
warning. After the first acceptance, your DAW can load it normally.

See [INSTALL.md](INSTALL.md) for full installation notes.

## Requirements

* Webcam (built-in or USB)
* DAW with VST3 or CLAP support (REAPER, Bitwig, Reason, Renoise, FL
  Studio, Ableton 11.3+, etc.)
* x86_64 CPU (Linux) or Apple Silicon (macOS arm64)

## License

MIT -- see [LICENSE](LICENSE).

This is a release-only mirror; source code is private. Bug reports
and feature requests are welcome via this repo's
[Issues](https://github.com/ClassyMan/wahface/issues) tab.
