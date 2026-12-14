# RIZEN-SOUNDS

A Chrome extension for per-tab audio enhancement, with a sound booster, 9-band equalizer, bass processing, spatial effects, speaker-brand profiles and laptop speaker tuning.

**Developed by Anunay Srivastava**

<p align="center">
  <img src="icons/logo.png" alt="RIZEN-SOUNDS logo" width="112">
  &nbsp;&nbsp;
  <img src="icons/anunay-srivastava.svg" alt="Anunay Srivastava logo" width="96">
</p>

## Features

- Per-tab audio enhancement and original/enhanced switching
- Volume boost and 9-band equalizer
- Bass, spatial, ambience and other sound-processing controls
- Speaker-brand and laptop-model tuning profiles
- Chrome Manifest V3 extension architecture

## Install locally (Chrome)

1. Download this repository or extract the ZIP.
2. Open `chrome://extensions` in Chrome.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Choose the `RIZEN-SOUNDS` folder (the folder containing `manifest.json`).

To publish through the Chrome Web Store, follow the [Chrome Web Store developer documentation](https://developer.chrome.com/docs/webstore/publish/).

## Project structure

- `manifest.json` — extension metadata and permissions
- `background.js` — extension service worker
- `popup.html`, `popup.css`, `popup.js` — extension interface
- `offscreen.html`, `offscreen.js`, `pitch-worklet.js` — audio processing
- `shared/` and `data/` — defaults and tuning data
- `icons/` — extension, brand and developer logos

## Developer

**Anunay Srivastava**

- [Search Anunay Srivastava on GitHub](https://github.com/search?q=Anunay+Srivastava&type=users)

If you have a verified developer profile or social URLs, replace the GitHub search link above with the direct profile links.

## Notes

- This project uses Chrome Manifest V3 and declares a minimum Chrome version in `manifest.json`.
- Review the requested browser permissions before loading the extension.
- Brand names and logos in the tuning library belong to their respective owners and are used for identification.
- No license has been added. Add a `LICENSE` file before publishing if you intend to grant reuse or redistribution rights.
