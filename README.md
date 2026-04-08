# 🎬 Image & Video Aspect Ratio Changer

A free, browser-based tool to change the aspect ratio of images and videos — no upload to any server, everything runs locally in your browser.

**Live Demo:** [https://&lt;your-username&gt;.github.io/img](https://your-username.github.io/img)

---

## ✨ Features

- 📷 **Image support** — PNG, JPG, WebP, GIF, and more
- 🎬 **Video support** — MP4, WebM, MOV, and more
- 🎯 **Presets** — 1:1, 16:9, 4:3, 9:16, 3:4, 21:9
- ✏️ **Custom ratio** — enter any W:H ratio you need
- 🔲 **Cover** (crop to fill) and **Contain** (letterbox) fit modes
- 🎵 **Audio preserved** in exported videos
- 💻 **100% client-side** — your files never leave your device

---

## 🚀 Hosting on GitHub Pages

1. Push this repository to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to `main` branch, root folder `/`
4. Your site will be live at `https://<your-username>.github.io/<repo-name>`

---

## 🛠 How It Works

| Feature | Technology |
|---|---|
| Image rendering | HTML5 Canvas API |
| Video preview | `<video>` + `requestAnimationFrame` |
| Video export | `MediaRecorder` + `canvas.captureStream()` |
| Audio capture | Web Audio API → `MediaStreamDestination` |
| File download | Blob URL + `<a>` element |

---

## 👨‍💻 Developer

**Farabi** · [rfarabi99@gmail.com](mailto:rfarabi99@gmail.com)
