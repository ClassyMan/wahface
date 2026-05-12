# Installing wahface

`wahface` is a face-tracking wah-pedal plugin distributed as VST3 + CLAP.
Pre-built bundles are uploaded as artifacts on every successful CI run
and attached to tagged releases.

## macOS (Apple Silicon, arm64)

1. Download `facewah-macos-arm64.zip` from the latest [release](https://github.com/ClassyMan/face-wah-vst/releases)
   (or from the latest green workflow run on the
   [Actions tab](https://github.com/ClassyMan/face-wah-vst/actions)).

2. Unzip. You'll get `FaceWah.vst3/` and `FaceWah.clap/`.

3. Drop the bundles into the system plugin folders:

   ```bash
   cp -r FaceWah.vst3 ~/Library/Audio/Plug-Ins/VST3/
   cp -r FaceWah.clap ~/Library/Audio/Plug-Ins/CLAP/
   ```

4. **First-launch Gatekeeper bypass.** The plugin isn't notarised
   yet, so macOS will refuse to load it the first time. Two options:

   * **In Finder:** right-click `FaceWah.vst3` (in the install
     location) and choose **Open**, accept the warning. Repeat for
     `FaceWah.clap`. macOS remembers the choice; subsequent loads
     are silent.
   * **Or in System Settings:** when your DAW reports the plugin
     was blocked, go to **System Settings → Privacy & Security**,
     scroll to the bottom, click **Allow Anyway** next to the
     wahface block notice.

5. **Camera permission.** The first time you load wahface, your DAW
   (REAPER, Ableton Live, Logic Pro, Bitwig...) will prompt for
   camera access. Grant it. If you missed the prompt, enable manually
   under **System Settings → Privacy & Security → Camera** -- toggle
   ON for your DAW.

6. Open your DAW, scan plugins, drop wahface on a guitar track, and
   pull a face at the camera.

### Notes

* The macOS build's camera picker shows only "Default Camera" for
  now -- it uses cv::VideoCapture's autodetect (AVFoundation). If
  you have multiple cameras and need to switch, change the **Camera
  Index** parameter via your DAW's Param menu (0/1/2... maps to
  AVFoundation's device list order). Proper friendly-named device
  enumeration is queued for a follow-up release.
* No code-signing yet. If you want the warning gone permanently,
  the project would need an Apple Developer ID + notarytool pass --
  not done for alpha.

## Linux (x86_64)

1. Download `facewah-linux-x86_64.zip` from the latest release or
   workflow artifact.

2. Unzip and drop the bundles:

   ```bash
   mkdir -p ~/.vst3 ~/.clap
   cp -r FaceWah.vst3 ~/.vst3/
   cp build/bin/FaceWah.clap ~/.clap/
   ```

3. Make sure your DAW has access to `/dev/video*` (usually means
   running as the same user that owns those devices). Most modern
   DAWs already do.

4. Open your DAW, scan plugins, drop wahface on a guitar track.

### System dependencies (Linux)

The pre-built bundle dynamically links against system OpenCV. Install
it via your distro:

```bash
sudo apt install libopencv-dev   # Debian / Ubuntu
sudo dnf install opencv-devel    # Fedora
```

## Building from source

Both platforms:

```bash
git clone --recurse-submodules https://github.com/ClassyMan/face-wah-vst
cd face-wah-vst
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build -j$(nproc 2>/dev/null || sysctl -n hw.logicalcpu)
cd build && ctest --output-on-failure   # optional: run the test suite
```

Install paths after build (DPF emits the right per-platform layout):

* macOS:
  ```bash
  cp -r build/bin/FaceWah.vst3 ~/Library/Audio/Plug-Ins/VST3/
  cp -r build/bin/FaceWah.clap ~/Library/Audio/Plug-Ins/CLAP/
  ```
* Linux:
  ```bash
  cp -r build/bin/FaceWah.vst3 ~/.vst3/
  cp build/bin/FaceWah.clap ~/.clap/
  ```

If you're hot-replacing the plugin while a DAW is running, use
`install -m 755` instead of `cp` so the rename is atomic and
doesn't trigger ETXTBSY:

```bash
install -m 755 build/bin/FaceWah.vst3/Contents/x86_64-linux/FaceWah.so \
  ~/.vst3/FaceWah.vst3/Contents/x86_64-linux/FaceWah.so
install -m 755 build/bin/FaceWah.clap ~/.clap/FaceWah.clap
```

## Reporting issues

Open an issue at <https://github.com/ClassyMan/face-wah-vst/issues>
with:
* OS + DAW + version.
* Whether the camera-permission prompt fired and was accepted.
* What the in-plugin pose-readout (bottom-left of the plugin window)
  shows when the issue happens (yaw / pitch / mode).
