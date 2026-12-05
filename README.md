# Portrait Lab

Two browser experiments that turn a photo into moving art, joined by one landing page.

**Live site:** https://imamuddin799.github.io/portrait-lab/

| Project | What it does | Link |
|---|---|---|
| Animated Character Portrait | Redraws a photo in keyboard characters that breathe, sway and ripple under the cursor | [Open](https://imamuddin799.github.io/portrait-lab/character-portrait/) |
| Drone Show Portrait | Flies a photo as a drone light show with fireworks, sound, a name and video download | [Open](https://imamuddin799.github.io/portrait-lab/drone-show/) |

## Features

- Plain HTML, CSS and JavaScript on `<canvas>`
- No libraries, no build step, no server
- Photos are processed in your browser and are not uploaded

## Project structure

```
portrait-lab/
├── index.html                 # landing page
├── character-portrait/
│   └── index.html             # Animated Character Portrait
├── drone-show/
│   └── index.html             # Drone Show Portrait
├── README.md
├── LICENSE
├── .gitignore                 # keeps photos and videos out of the repo
└── .nojekyll                  # tells GitHub Pages to serve files as they are
```

## Run locally

Download or clone the repo, then double-click `index.html`.

```bash
git clone https://github.com/imamuddin799/portrait-lab.git
cd portrait-lab
```

To run it as a website instead (closer to how GitHub Pages serves it):

```bash
python -m http.server 8000      # then open http://localhost:8000
```

## How to use: Animated Character Portrait

1. Click **Choose a photo**, or drop one on the page. The animation starts straight away.
2. Move the mouse (or drag a finger) for ripples; click or tap for a larger ripple.
3. Use the buttons at the bottom, or the keys.

| Button | Key | Action |
|---|---|---|
| Photo | U | Choose another photo |
| Theme | T | Dark / paper theme |
| Replay | R | Replay the intro |
| Save | S | Save the current frame as PNG |

Best results: a centred, front-facing head-and-shoulders photo with a plain white or transparent background. The reveal and hair movement assume the face is near the middle.

## How to use: Drone Show Portrait

1. Pick **Face portrait** or **Full image**.
2. Optionally type a name (up to 24 characters; English letters, digits, `- ! . ♥`).
3. Choose how many shows to record (1 to 5).
4. Choose, drop or paste a photo. The show and the recording start.

| Key | Button action |
|---|---|
| U | Upload another photo |
| N | Change the name |
| F | Face portrait / full image |
| R | Replay |
| S | Save image as PNG |
| V | Download video (appears when recording finishes) |
| M | Sound on / off |

- One show lasts 27 seconds, so the default of 2 shows takes about 54 seconds to record.
- Keep the tab visible while recording; switching away restarts it.
- Click the sky to jump to the portrait reveal.
- Browsers start sound only after your first click or key press.
- The video is WebM or MP4, depending on the browser.

Optional URL settings, for example `drone-show/?name=ASHA&mode=full&shows=1`:

| Parameter | Values |
|---|---|
| `name` | Text to write in drones |
| `mode` | `face` or `full` |
| `shows` | 1 to 5 |
| `photo` | Path or URL of an image (another site must allow cross-origin use) |

## Hosting

This is a static site, served by GitHub Pages. There is nothing to build or install.

## Privacy

Neither project sends your photo anywhere. Settings such as theme, name, mode and sound are remembered in your browser's local storage.

## Browser support

Use a current version of Chrome, Edge, Firefox or Safari. Video recording depends on the browser's `MediaRecorder` support; the video button stays hidden where it is not available.

## Author

**Imamuddin Ansari**, [@imamuddin799](https://github.com/imamuddin799)

## License

[MIT](LICENSE)
