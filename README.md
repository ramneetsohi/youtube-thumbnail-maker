# 🎬 YouTube Thumbnail Maker

A free, single-file YouTube thumbnail creator that runs entirely in your browser. Design a click-worthy **1280×720** thumbnail with big bold text, gradient backgrounds or your own photo, preset styles, and emoji stickers — then download it as PNG or JPG.

No sign-up, no watermark, no uploads — your images never leave your device.

## ✨ Features

- **Exact YouTube size** — canvas is 1280×720, preview scales to your screen
- **Big bold title text** with thick black outline + drop shadow (the classic high-CTR look), multi-line support, optional ALL CAPS
- **Subtitle line** in an accent colour, plus a **corner badge** (e.g. `NEW VIDEO`, `BREAKING`, `LIVE`)
- **Emoji / sticker support** — type any emoji or tap the quick picker 🔥😱🤯💰
- **10 gradient background themes**, or **upload your own background photo** (auto cover-fit)
- **Background darkening slider** so text pops over busy photos
- **Full text controls** — title/subtitle size, horizontal & vertical position, left/center/right alignment, title and accent colours
- **4 one-click preset styles**: 🎮 Gaming, 📰 News, 📸 Vlog, 🛠 Tutorial
- **Download as PNG or JPG** at full resolution
- Fully responsive — design on phone or desktop

## 🚀 How to use

1. Open `index.html` in any modern browser. Or host it free with GitHub Pages.
2. Pick a preset, or start from the default design.
3. Type your title (keep it to 3–5 big words — most viewers see thumbnails tiny on a phone).
4. Choose a gradient or upload your own background image.
5. Adjust colours, sizes, and position until it pops.
6. Click **Download PNG** (best quality) or **Download JPG** (smaller file), then upload it in YouTube Studio.

### GitHub Pages (optional)

Repo **Settings → Pages → Deploy from branch → `main` / root**, and your thumbnail maker is live at `https://<username>.github.io/youtube-thumbnail-maker/`.

## 💡 Thumbnail tips

- 3–5 words maximum, readable at postage-stamp size
- One clear emotion or object — don't crowd the frame
- High contrast: bright text, dark outline, darker background
- Don't repeat your whole video title in the thumbnail; tease, don't duplicate

## 🛠 Tech

- Single `index.html` — vanilla HTML/CSS/JavaScript, zero dependencies
- HTML5 Canvas for rendering and export (`toDataURL`)
- Uploaded images are processed locally via `URL.createObjectURL` — never sent anywhere

## 🗺 Roadmap

- [ ] Drag text and stickers directly on the canvas
- [ ] More fonts (Google Fonts) and text effects (glow, gradient fill)
- [ ] Shapes/arrows/circles overlay tools
- [ ] Save and reload designs in `localStorage`
- [ ] Shorts cover size (1080×1920) and Instagram post presets

## 🤝 Contributing

Issues and pull requests are welcome — new presets, gradient themes, and canvas tools are great first contributions. Please keep the project dependency-free and single-file if possible.

## 📄 License

[MIT](LICENSE) — free to use, modify, and share.
