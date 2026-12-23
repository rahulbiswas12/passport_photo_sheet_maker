# 📸 Passport Photo Sheet Maker

**Turn one photo into a print-ready sheet of passport photos — free, in your browser, in under a minute.**

### 👉 [Try it live](https://rahulbiswas12.github.io/passport_photo_sheet_maker/)

No installation. No sign-up. No watermark.

---

## Why this exists

Getting passport photos usually means a trip to a studio, waiting, and paying for a full sheet when you only need a few copies. If you have a printer at home — or a photo shop nearby that prints 4 × 6 inch photos — you can make the sheet yourself from any good photo on your phone.

This tool does the fiddly part for you: exact photo size, correct spacing for cutting, and a sheet that prints at true size on standard 4 × 6 inch photo paper.

**Useful for:** passport and ID applications, exam and job application forms, school/college admissions, visa paperwork, and couple photos for documents that ask for both partners together.

## How it works

1. **Add your photo** — drag and drop, tap to browse, or paste. JPG, PNG and other common formats work.
2. **Check the crop** — the tool finds the face and frames it automatically. Drag to move, scroll or pinch to zoom, and use the straighten slider if the photo was clicked at a slight angle.
3. **Pick how many** — 3, 6, 9 or 10 copies on one 4 × 6 inch sheet.
4. **Print or download** — print directly, save a high-quality JPEG, or download a layered PSD for Photoshop.

That's it. The sheet making runs on your phone or computer. Optional background removal uses your own Cutout.pro API key — only then is the photo sent to Cutout.pro.

## Features

- 👤 **Single photo** — exact 25 × 35 mm, the standard passport size
- 👫 **Couple photo** — exact 35 × 25 mm with both faces in frame, placed sideways on the sheet so 3 fit in one row at full size
- 🔢 **3 / 6 / 9 / 10 copies** per sheet, with a 5 mm gap between photos so each one is easy to cut out cleanly
- 👨‍👩‍👧 **Multiple people on one sheet** — upload 2–3 separate photos together, each person starts with 3 copies and you can change each count with − / + (up to 10 photos total)
- 🎯 **Automatic face framing** with full manual control — drag, zoom, sliders, and a straighten/tilt adjustment (−15° to +15°) that keeps your crop position
- 🎛️ **Clean, simple controls** — a 4 px black border around each photo (on by default, one tick to remove) and per-person brightness, contrast, saturation, highlights and shadows sliders right on the page
- 🖨️ **One-click printing** at exact 4 × 6 inch size, plus light cut guides if you want them
- 🖼️ **High-quality JPEG** export at 300 DPI, ready for any photo printer or print shop
- 🗂️ **Layered PSD** export for Photoshop — every photo on its own layer, in the classic format that even very old Photoshop versions can open
- 📱 **Works on phones and desktop** — big tap targets, no sideways scrolling
- ✂️ **Optional background removal (Version 3)** — paste your own [Cutout.pro](https://www.cutout.pro/user/secret-key) API key, tick "Remove background", and uploads are automatically placed on a light sky-blue background. The key is stored only in your browser. No key or unticked = works exactly as before, photo never leaves your device

## Printing guide (important for exact size)

Passport photos must be the exact size, so print settings matter:

1. Use **4 × 6 inch** photo paper.
2. Set scale to **Actual size / 100%** — never "Fit to page", which shrinks the photos.
3. Turn on **borderless** printing if your printer offers it.
4. Cut along the gaps between photos.

> **Tip:** If the print window opens with A4 selected, change the paper size to 4 × 6 once — your browser usually remembers it for next time.

No printer at home? Download the JPEG and take it to any photo studio — ask them to print it on 4 × 6 paper at actual size. It costs the price of one photo print.

## Photo tips for best results

- Face the camera straight, with a plain, light background
- Good, even light on the face — avoid harsh shadows
- Keep some space around the head and shoulders so the crop has room to work
- For couple photos, stand close together at a similar height

## Tech

A single self-contained HTML file — vanilla JavaScript and Canvas, no build step, no dependencies, no tracking. Open `index.html` in any modern browser, or host it anywhere static (this repo is deployed with GitHub Pages).

## License

Free to use. If it saved you a trip to the studio, a ⭐ on this repo is appreciated!
