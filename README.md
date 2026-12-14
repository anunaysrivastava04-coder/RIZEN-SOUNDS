<div align="center">

<img src="icons/logo.png" alt="RIZEN-SOUNDS logo" width="112">

# RIZEN-SOUNDS

### Make every tab sound better.

**A powerful Chrome audio-enhancement extension with volume boosting, a 9-band equalizer, bass processing, spatial effects, voice changing, and device-specific sound profiles.**

[![GitHub](https://img.shields.io/badge/GitHub-Anunay%20Srivastava-181717?style=for-the-badge&logo=github)](https://github.com/anunaysrivastava04-coder)
[![Instagram](https://img.shields.io/badge/Instagram-anunay__srivastava108-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/anunay_srivastava108)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Anunay%20Srivastava-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anunay-srivastava-2638a1362/)

<img src="icons/anunay-srivastava.svg" alt="Anunay Srivastava logo" width="68">

**Developed by [ANUNAY SRIVASTAVA](https://github.com/anunaysrivastava04-coder)**

[Features](#-features) · [Installation](#-installation) · [How-to-use](#-how-to-use) · [Keyboard-shortcuts](#-keyboard-shortcuts) · [Privacy](#-privacy) · [Credits](#-developer--connect)

</div>

---

## 🔊 What is RIZEN-SOUNDS?

**RIZEN-SOUNDS** is a Chrome extension designed to give you more control over the sound playing in your browser. Enable audio enhancement on a tab and shape its sound with a collection of processing tools—from everyday volume adjustment and equalisation to bass enhancement, spatial effects, ambience, and voice effects.

The extension includes ready-to-apply sound profiles for supported external speaker brands and laptop speaker configurations. Profiles are starting points: you can adjust the controls and save your own version.

> **Please note:** RIZEN-SOUNDS processes browser-tab audio. It is not a system-wide Windows/macOS audio enhancer, and it does not modify audio in apps outside the browser.

## ✨ Features

### 1. Per-tab audio enhancement
- Enable enhancement on the browser tab you choose.
- Switch between **Enhanced** and **Original** audio using the bypass control.
- Manage multiple enhanced tabs with the individual-tab mixer.
- Option to automatically enable enhancement when you open the extension on a tab.
- Live audio spectrum display in the popup.

### 2. Volume booster
- Increase or reduce the volume of the captured tab audio.
- Adjustable boost controls and configurable volume-step size.
- Quick volume controls and keyboard shortcuts.
- A limiter is included in the audio-processing chain.

**Listening safety:** High boost levels can cause distortion and may damage speakers or hearing. Increase volume gradually and keep listening levels comfortable.

### 3. 9-band equalizer
- Nine adjustable frequency bands.
- Per-band gain control with a stated range of ±10 dB.
- Save custom equalizer settings.
- Use the equalizer alongside the other enhancement controls.

### 4. Bass and tone controls
- **Bass Boost** for stronger low frequencies.
- **Punch** adds bass-related harmonics to help bass remain perceptible on smaller laptop speakers.
- Separate **Bass** and **Treble** tone controls.
- **Instrument** and **Vocal** controls for tonal shaping.

### 5. Audio enhancers and effects
- **UHQ / DSEE-style upscaler:** designed to restore a sense of high-frequency detail in compressed music.
- **Concert Hall:** adds reverb and a live-venue-style ambience, with adjustable mix and hall size.
- **Loudness normaliser:** helps even out quieter and louder parts.
- **Voice changer:** includes Normal, Deep, Giant, Chipmunk, Robot, Alien, and Custom options, with pitch adjustment.

The upscaler is an audio effect; it cannot recover source information that is completely absent from the original recording.

### 6. Atmos-style spatial audio
RIZEN-SOUNDS includes its own stereo spatial-processing engine with controls for:
- Stereo width
- Height / air
- Room reflections
- Environment and scenario profiles

The interface describes this as Atmos-style or 360-style spatial audio. **It is RIZEN's own processing—not licensed Dolby Atmos, and it does not decode Dolby Atmos content.**

### 7. Nine sound / acoustic modes
Choose a listening profile for the type of content or experience you want:
- Smart
- Movie
- Gaming
- Music
- Immersive 3D
- Stage
- Party
- Breezy
- Theater (5.1-channel style)

Each mode provides a different sound-shaping starting point.

### 8. External speaker and headphone profiles
The extension includes **48 external-speaker brand tunings**, with two editable tuning options per brand in the extension's profile library.

Choose the speaker, headphones, or car audio system you use, apply a starting profile, then fine-tune and save your version.

The profiles are RIZEN's own starting-point tunings based on perceived brand sound characteristics. They are **not official manufacturer presets or manufacturer-endorsed data**.

### 9. Laptop speaker profiles
- Includes **124 laptop model-group tunings**, as stated in the extension manifest.
- Two tuning options are provided for each listed model group.
- Profiles are organised around speaker configurations / classes.
- Apply a profile, fine-tune it, and save your own version.

Laptop configurations can vary even within the same model family. Check your exact model and speaker configuration; treat a profile as a starting point rather than a guaranteed factory calibration.

### 10. Mixer and output controls
- Individual volume control for enhanced tabs.
- Control multiple enhanced tabs from the mixer.
- Left/right audio balance.
- Bluetooth audio-sync delay to help align sound with video.
- Mono audio option to mix left and right channels into one channel.

### 11. Presets, settings and backup
- Save custom equalizer and tuning configurations.
- Export and import settings using the built-in backup controls.
- Reset settings when you want to start over.
- Configure automatic enhancement and volume-step behaviour.

## 🧭 How to use

1. Install the extension in Chrome (see [Installation](#-installation)).
2. Open a tab that is playing audio.
3. Click the **RIZEN-SOUNDS** extension icon.
4. Enable enhancement for that tab.
5. Adjust the volume, equalizer, bass, effects, or spatial controls.
6. Open **Speakers** or **Laptops** to choose a device profile.
7. Use **Save my version** / the save controls to keep your customised tuning.
8. Open **Mixer** to manage enhanced tabs and their levels.

To hear the original tab audio without removing your settings, use the **Enhanced / Original** bypass control.

## ⌨️ Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Alt` + `Shift` + `B` | Switch between Enhanced and Original sound |
| `Alt` + `Shift` + `↑` | Increase boost volume |
| `Alt` + `Shift` + `↓` | Decrease boost volume |
| `Alt` + `Shift` + `G` | Toggle bass boost |

Shortcuts are declared in the extension manifest. Chrome may let you customise extension shortcuts at `chrome://extensions/shortcuts`.

## 💻 Installation

### Load unpacked in Google Chrome

1. Download this repository using **Code → Download ZIP**, then extract it.
2. Open `chrome://extensions` in Google Chrome.
3. Turn on **Developer mode**.
4. Click **Load unpacked**.
5. Select the project folder that contains `manifest.json`.
6. Pin RIZEN-SOUNDS to the Chrome toolbar for convenient access.

**Requirements**
- Google Chrome 116 or later (minimum version declared by the manifest).
- The extension uses Chrome Manifest V3.

### Project structure

```text
RIZEN-SOUNDS/
├── manifest.json
├── background.js
├── popup.html
├── popup.css
├── popup.js
├── offscreen.html
├── offscreen.js
├── pitch-worklet.js
├── shared/
│   └── defaults.js
├── data/
│   ├── brand-logos.js
│   ├── laptops.js
│   ├── laptop-models.js
│   ├── speakers.js
│   └── links.js
└── icons/
    ├── icon16.png
    ├── icon32.png
    ├── icon48.png
    ├── icon128.png
    ├── logo.png
    ├── anunay-srivastava.svg
    └── brands/
```

## 🔐 Permissions and privacy

RIZEN-SOUNDS declares these Chrome permissions:

| Permission | Purpose in the extension |
|---|---|
| `tabCapture` | Capture audio from a tab when enhancement is enabled |
| `offscreen` | Run audio processing in an offscreen document |
| `storage` | Store extension settings and saved configurations |
| `activeTab` | Access the active tab for the extension's tab-specific workflow |

The extension's About panel describes audio processing as running on-device, with no audio or data leaving the browser. The project is designed around local browser audio processing. Review the source code and Chrome permission prompts before installation, as you should with any extension.

## 🛠️ Audio processing overview

The extension's About panel describes a Web Audio processing chain that includes:

**Voice changer → 9-band equalizer → tone controls → bass boost → UHQ-style processing → spatial processing → concert hall → balance → limiter → volume booster**

The available controls and their order may depend on the active settings and implementation.

## ⚠️ Important notes and trademarks

- RIZEN-SOUNDS' spatial and upscaling effects are independently described in the extension as RIZEN's own processing engines.
- “Atmos-style”, “360-style”, and “DSEE-style” describe the intended listening effect; they do not mean the extension is licensed by or affiliated with Dolby or Sony.
- Dolby, Dolby Atmos, Sony, DSEE, and all speaker / laptop manufacturer names and logos are trademarks or property of their respective owners.
- Brand and device profiles are independent RIZEN-SOUNDS presets, not official manufacturer calibration data.
- Audio enhancement results depend on the source recording, browser, operating system, output device, and listening level.
- Avoid excessive volume boost. Protect your hearing and speakers.

## 👨‍💻 Developer & Connect

<div align="center">

<img src="icons/anunay-srivastava.svg" alt="Anunay Srivastava monogram" width="88">

### ANUNAY SRIVASTAVA

**Creator and Developer of RIZEN-SOUNDS**

[![GitHub](https://img.shields.io/badge/GitHub-Follow%20me-181717?style=for-the-badge&logo=github)](https://github.com/anunaysrivastava04-coder)

[![Instagram](https://img.shields.io/badge/Instagram-Follow%20me-E4405F?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/anunay_srivastava108)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/anunay-srivastava-2638a1362/)

**Developed by ANUNAY SRIVASTAVA**

</div>

---

<div align="center">

**RIZEN-SOUNDS — Shape your sound. Your tab. Your tuning.**

</div>
