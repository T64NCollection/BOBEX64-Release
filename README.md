# BOBEX64 Chill Pill

A free stereo chorus plug-in inspired by the DOD FX64 Ice Box. Chill Pill brings four familiar controls to an original BOB pedal-series design, from a subtle shimmer to a deep, swirling chorus.

<img src="Assets/ChillPill-M005.webp" alt="BOBEX64 Chill Pill plug-in with ICE, COLD, DEEP and FREEZE knobs, red LED and footswitch" width="350">

*Chill Pill M005 in the plug-in editor.*

## Download

**Version 0.1.0 (M005)** is available for Windows x64 (VST3 and standalone) and Apple Silicon Macs (Audio Unit).

[Download Chill Pill for Windows](https://github.com/T64NCollection/BOBEX64-Release/releases/download/v0.1.0/BOBEX64-Chill-Pill-0.1.0-Windows-x64.zip) or visit the [v0.1.0 release page](https://github.com/T64NCollection/BOBEX64-Release/releases/tag/v0.1.0). The ZIP includes an illustrated quick-start guide, installation instructions and a checksum list. A separate ZIP checksum is available on the release page.

The Windows build is unsigned, so Windows SmartScreen or antivirus software may show a warning. Download it from the official release page and use it at your own risk.

See [Windows installation](WINDOWS_INSTALL.txt) for setup and troubleshooting.

### macOS (Apple Silicon)

[Download Chill Pill for Mac](https://github.com/T64NCollection/BOBEX64-Release/releases/download/v0.1.0/BOBEX64-Chill-Pill-0.1.0-macOS-Apple-Silicon-AU.zip) — AUv2, macOS 15 or later. Tested successfully in Logic Pro.

Quit your DAW, extract the ZIP and copy the entire component into `~/Library/Audio/Plug-Ins/Components/`. Reopen your DAW and rescan if necessary. The included illustrated guide explains installation. The AU is ad-hoc signed, not notarized by Apple. If macOS blocks it, check Privacy & Security for Open Anyway, if offered and you trust the download.

## Controls

| Control | What it does |
| --- | --- |
| ICE | Sets the amount of chorus |
| COLD | Sets the speed of the movement |
| DEEP | Sets the depth of the sweep |
| FREEZE | Adjusts the brightness of the chorus |

Click the footswitch to turn the effect on or bypass it. The red LED lights when the effect is on. Double-click a knob to return it to its starting value.

There are **11 factory presets**. Try **Reference Match** for the setting chosen during listening comparisons, **Subtle Doubler** for a gentle layer, or **Glassy 90s Clean** for a brighter chorus. Presets leave the footswitch in its current position.

Chill Pill supports mono, stereo and mono-to-stereo processing. Its stereo output is designed to retain the chorus when mixed down to mono.

## How it was developed

Chill Pill was inspired by the sound and control layout of the DOD FX64 Ice Box. We studied the original circuit and used pedal demo recordings to guide listening comparisons. We did not have an original pedal available for direct measurement, so the result is our interpretation of its character.

The Windows VST3 was tested in REAPER on two Windows computers. The owner also checked controls, bypass, project recall and mono rendering. Automated Windows tests cover the processing core, routing, processor and editor. The standalone app is included in the Windows package. The native Apple Silicon AU passed Apple’s AU validator and was successfully tested in Logic Pro by an independent tester.

## Help us out — for science! 🧊

If you have an original DOD FX64 Ice Box and would like to donate one to the project for research, we'd love to put it on the test bench. A loan or pedal-only recordings would also be a big help. Having an original to compare would help us check our assumptions and refine Chill Pill.

If you'd like to help, please [open an issue](https://github.com/T64NCollection/BOBEX64-Release/issues) so we can get in touch. There's no need to buy or modify a pedal just to help.

## Credits

Chill Pill was developed with substantial AI assistance, including implementation, circuit research, testing and documentation. The project's human creator directed the design, evaluated the sound, and tested it in REAPER.

BOBEX64 is an independent project and is not affiliated with DOD or DigiTech. VST is a trademark of Steinberg Media Technologies GmbH.

Built with [JUCE 8.0.12](https://github.com/juce-framework/JUCE/tree/29396c22c93392d6738e021b83196283d6e4d850). See the [third-party notices](ThirdPartyNotices/NOTICES.txt) included with the download.
