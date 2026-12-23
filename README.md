# ASCII Portrait Studio

Turn any photo into a living ASCII character portrait. Blinking eyes, drifting hair, a cursor-reactive spotlight, and live controls for detail, tone, colour and character set. Export the result as a PNG, a GIF or a video.

Everything runs in the browser. Your photos are never uploaded.

## Features

- **Live animation:** eyes blink, hair sways, the scene breathes, and characters scramble into place during the opening reveal.
- **Cursor reactive:** a soft spotlight follows the pointer, the eyes track it, and clicks send out ripples.
- **Set up eyes:** a three-click calibration (both eyes and the chin) switches on blinking and eye-tracking.
- **Live controls:** detail, character density, brightness, contrast, animation speed (0 pauses), colour or neon-green mono, dark or paper background, and five character sets (Classic, Minimal, Blocks, Dots, Binary).
- **Export:**
  - PNG of the current frame (`S`).
  - Animated GIF, 4, 6 or 8 seconds, 10 fps, looping. Encoded in the page, with no external library.
  - Video, 4, 6 or 8 seconds. Recorded by the browser: MP4 where supported, otherwise WebM.
- **Privacy:** all image processing is local. There is no upload step, no backend and no analytics.
- **Responsive:** works on desktop, laptop, tablet and phone.

## Quick start

No build step and no dependencies.

1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
2. Scroll to **The studio** or click **Create Your Portrait**.
3. Drop a photo onto the drop zone, or click it to choose a file.
4. Adjust the controls. Optionally press **Set up eyes** and click both eyes and the chin.
5. Save a PNG, or use **Download GIF** / **Download video**.

A plain, well-lit portrait with a simple background gives the cleanest result.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| `C` | Set up eyes (calibration) |
| `R` | Restart the reveal |
| `S` | Save the current frame as PNG |
| `T` | Toggle dark / paper background |
| `D` | Toggle debug overlay |
| `Esc` | Cancel calibration or close a message |

## Project structure

```
.
├── index.html   # The whole app: markup, styles, engine and studio script
└── README.md
```

`index.html` is a single self-contained file. The sections are:

1. **Settings block:** `window.PORTRAIT_SETTINGS` and `window.PORTRAIT_SRC`. Calibrated eye and face positions are stored here.
2. **Engine:** the canvas renderer. It samples the photo, maps brightness to characters, and runs the blinking, hair, ripple and backdrop animation.
3. **Studio controls:** sliders, colour and background toggles, character sets, actions and export.
4. **Landing script:** drop-zone behaviour, scroll reveals, background sparks, and the hero preview animation.

## Configuring a portrait

Press `C` to calibrate. When you finish, the page copies the calibrated values to the clipboard. Paste them into the `window.PORTRAIT_SETTINGS` block at the top of the script in `index.html` so they apply every time the page loads.

## Exporting

**PNG:** saves the current canvas frame.

**GIF:** restarts the reveal and samples the canvas at 10 fps for the chosen length. It builds a 256-colour palette from the frames (median cut), maps each pixel to its nearest palette colour, compresses the frames with LZW, and writes a looping GIF89a file. The output is 360 pixels wide. Encoding takes a moment for 8-second exports.

**Video:** uses `canvas.captureStream()` with `MediaRecorder`. Supported formats depend on the browser, so the file extension is `.mp4` or `.webm` to match.

Animation must be running to export. If speed is set to 0, the export is refused with a message.

## Browser support

| Feature | Requirement |
| --- | --- |
| Core portrait and animation | Any modern browser with Canvas 2D |
| GIF export | Canvas 2D `getImageData` |
| Video export | `MediaRecorder` and `canvas.captureStream` (Chrome, Edge, Firefox, Safari 14.1+) |
| Backdrop blur and glass panels | Degrades gracefully where `backdrop-filter` is unsupported |

## Optional external resource

The page loads two typefaces, Inter and Orbitron, from Google Fonts. This is the only network request the page makes, and it does not involve your images. To remove it, delete the three `<link>` lines for `fonts.googleapis.com` and `fonts.gstatic.com` in the `<head>`. The page falls back to system fonts.

## Performance notes

- Animation runs on `requestAnimationFrame`. A frame clock with a 0.1 s cap keeps motion smooth after the tab is backgrounded.
- Changing detail or re-rendering the portrait shows a short loading veil while the characters are rebuilt.
- Very large photos take longer to process. Scaling the photo down before loading gives a faster result with little visible loss.
- Exports hold the sampled frames in memory until encoding finishes. An 8-second GIF uses roughly 20 MB of temporary memory.

## Testing

The project has no test suite in the repository. The behaviour was checked with a headless DOM simulation covering the upload path, controls, actions, keyboard access and the GIF export. The GIF output was decoded with Pillow to confirm the frame count, dimensions and colours. Video export and the visual layout have been checked only by inspection and should be tested in a real browser.

## Credits and licence

Design and engine by the project author. Add a licence before publishing. The app itself uses no third-party code beyond the optional Google Fonts above.
