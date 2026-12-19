# PhaseFlow — Phase: Is it in sync?


<!-- payhip-funnel -->
> **▶ Get PhaseFlow ready to use:** [Buy on Payhip — instant download](https://payhip.com/b/kj5aN?utm_source=github&utm_medium=readme&utm_campaign=PhaseFlow) · Support: amexsimoes@gmail.com
> Prefer building from source? This repo has you covered — see the install/build docs below.
<!-- /payhip-funnel -->

**Live EEG phase biofeedback.** PhaseFlow connects to a Muse or OpenBCI
Ganglion headset over Bluetooth Low Energy, computes the Kuramoto order
parameter r from the live EEG stream (alpha band, 8–12 Hz), and feeds it
back as a bar, a number and a sine tone whose pitch follows r.

Part of the **Phase** family: PhaseVib (phone vibration/bearing check),
PhaseScope (EEG file analysis) and PhaseFlow (live EEG biofeedback). One
question across all three: *is it in sync?*

## Paper

[PhaseFlow: A Live Kuramoto-R Biofeedback System for Android Using Bluetooth EEG](paper/phaseflow.tex) ([PDF](paper/phaseflow.pdf))

## Features

- Bluetooth Low Energy connection to Muse and OpenBCI Ganglion headsets
  (4 EEG channels; 256 Hz Muse, 200 Hz Ganglion)
- 4th-order Butterworth bandpass (alpha 8–12 Hz, fixed in the current UI),
  Hilbert-transform instantaneous phase
- Live Kuramoto order parameter r, updated about four times a second
- Audio feedback — sine tone, pitch mapped to r (200–800 Hz)
- Visual feedback — bar + numeric display
- Baseline = average of the first few r readings after streaming starts,
  shown as the bar target
- **No INTERNET permission**, no account, no ads; EEG never leaves the phone

## Honest limits

- Research and wellness exploration only. **Not a medical device.** It does
  not diagnose, treat, cure or prevent any condition, and r is not a
  clinical measure of anything.
- You need a supported headset; there is no demo/simulated mode.
- Headset firmware varies — connection is implemented for Muse (Classic and
  Athena) and Ganglion protocols, but not every firmware revision can be
  guaranteed. The app auto-connects to the first matching device it finds,
  so scan near your own headset.
- Bluetooth permissions are required (scan/connect on Android 12+; fine
  location on Android 11 and below, as Android requires for BLE scanning).
  There is no network permission.

## Install

- **APK from Releases:** download the APK attached to a release on the
  [Releases page](../../releases) and open it on your Android device
  (allow installation from your browser/file manager when prompted).
  CI-built APKs are unsigned (release build) or debug-signed (fallback) —
  no signing key is stored in CI.
- **Build from source:** JDK 17+ and Android SDK 34, then
  `./gradlew assembleDebug`; APK lands at
  `app/build/outputs/apk/debug/app-debug.apk`.

## Licence

GPL-3.0-or-later. See [LICENSE](LICENSE).
