<p align="center">
  <img src="images/SSB.svg" width="320" alt="SSB — Steam Showcase Builder">
</p>

<p align="center">
  <a href="https://andreyoleksyuk.github.io/steam-showcase-builder/"><img src="https://img.shields.io/badge/OPEN-SSB-5ec8f0?style=for-the-badge&logo=steam&logoColor=white" alt="Open SSB"></a>
  <a href="https://github.com/andreyoleksyuk/steam-showcase-builder/stargazers"><img src="https://img.shields.io/github/stars/andreyoleksyuk/steam-showcase-builder?style=for-the-badge&logo=github&label=STARS&color=f5c518" alt="Stars"></a>
  <a href="https://github.com/andreyoleksyuk/steam-showcase-builder/commits"><img src="https://img.shields.io/github/last-commit/andreyoleksyuk/steam-showcase-builder?style=for-the-badge&label=UPDATED&color=4c1" alt="Last update"></a>
</p>

## About
SSB — Steam Showcase Builder. A free, no-install editor for Steam profile showcases: artwork, featured and workshop layouts, 3D glass logos, neon borders, seamless profile backgrounds and optimized GIF export. Runs entirely in your browser.


## Preview
![Preview](images/ui_preview.png)

## Features

### 🧩 Layouts
- **Three showcase modes:** Featured Artwork (1 wide image), Artwork Showcase (main + side strip), Workshop Showcase (5 columns)
- Each mode keeps its own layout — switch freely without losing your work
- **Clear showcase** in one click if you only need a background artwork

### 🧱 Blocks
- **Logo** — 2D animations (spin, pulse, float, swing, glitch, shine) or a real **3D logo** made from your image: liquid glass with iridescent shimmer, chrome or original colors, 2D → 3D transition
- **Widget** — stats, progress bars, level ring, clock, equalizer, marquee
- **Artwork** — image, GIF or video with fit, zoom and caption
- **Message** — rich text: alignment, padding, line/letter spacing, gradient, outline, glow, `**bold**`, `*italic*`, `==accent==`, typewriter animation
- **Links** — icon, title and address
- **Platforms** — any number of icons with auto-wrap, rounding (up to circles), backing plates and drag-to-reorder
- **Nickname** — vertical or horizontal, gradient, glow, shimmer / wave / neon flicker

### 🎨 Style
- Frosted-glass panels with background blur
- **Neon & animated borders:** neon, rotating gradient, running lights, HUD corners, double line, glow pulse
- Glowing frame around the whole showcase
- **Custom fonts** (TTF, OTF, WOFF, WOFF2)

### 🖼 Seamless profile background
- Cuts the showcase out of your Steam profile background at the exact coordinates, so it blends in like it's transparent
- Supports static and animated backgrounds (still-frame picker)
- **Profile view** — a live mock-up of your Steam profile around the showcase

### 🛠 Editor
- Drag & resize blocks with **smart guides and snapping** (Figma-style)
- Center / full-width buttons, undo & redo, keyboard nudging
- Drop or paste images straight onto blocks
- Projects save automatically in your browser

### 📤 Export
- **PNG**, **animated GIF** and video for every showcase part
- Seamless GIF loops and auto-compression to a size limit (e.g. 5 MB)
- Smart GIF encoder: static parts are stored once, colors stay accurate

### 🌐 Other
- 5 languages: English, Українська, Русский, Español, Deutsch
- Runs 100% in the browser — no install, no account, files never leave your device

## Showcase modes

<div align="center">
<table>
  <tr>
    <td align="center"><img src="images/mode_single.png" width="260" alt="Featured Artwork"></td>
    <td align="center"><img src="images/mode_split.png" width="260" alt="Artwork Showcase"></td>
    <td align="center"><img src="images/mode_five.png" width="260" alt="Workshop Showcase"></td>
  </tr>
  <tr>
    <td align="center"><b>Featured Artwork</b><br><sub>1 file · 1423×2085</sub></td>
    <td align="center"><b>Artwork Showcase</b><br><sub>2 files · 1143 + 226</sub></td>
    <td align="center"><b>Workshop Showcase</b><br><sub>5 files · 5 × 268</sub></td>
  </tr>
</table>
</div>

## ⚡ Smart GIF encoder

GIF is an old format: every frame can hold only 256 colors, and file size grows fast. Steam artwork uploads also have size limits. So instead of a generic converter, SSB ships its own GIF encoder built specifically for showcases.

**Static parts are stored only once.**
Most of a showcase doesn't move — background, text, icons, links. The encoder compares every frame with the previous one using the original image data and writes only the pixels that actually changed. Everything else stays transparent and reuses the previous frame. A showcase with one spinning logo weighs about as much as the logo animation itself.

**Only the changed area is encoded.**
For each frame, the encoder finds the smallest rectangle that contains all the changes and saves just that region instead of the full 1143×2085 image.

**Accurate colors, no flicker.**
Each frame gets its own 256-color palette, built with the *median cut* algorithm. It spreads colors evenly across the whole image, so small details like platform icons keep their true colors instead of being swallowed by a large gradient. Unchanged pixels are never re-encoded, so static elements can't shimmer or shift color between frames.

**Animated frames get the full palette.**
After the first frame, the palette is built only from the pixels that move, so animated elements like a liquid-glass 3D logo get all 256 colors for themselves.

**Automatic size fitting.**
Set a limit, for example 5 MB, and the encoder will try to fit it automatically: first it lowers the number of colors, then the frame rate, until the GIF is small enough. You always see the result size before saving.

**Seamless loops.**
All animations in SSB are synced to one loop length, so the GIF loops without a visible jump. If nothing moves on the showcase, the GIF is saved as a single frame.

**Runs locally.**
Encoding happens entirely in your browser — nothing is uploaded to a server.

## 🔒 Privacy

SSB runs entirely in your browser. Your images, fonts and projects are never uploaded anywhere — they are stored only in your browser's local storage and stay on your device. SSB has no accounts, no analytics and no tracking. The site is hosted on GitHub Pages and loads fonts from Google Fonts, so these services may receive standard technical data such as your IP address, as with any website.
