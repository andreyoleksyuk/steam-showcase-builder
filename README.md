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

## 📥 How to put your showcase on Steam

### Before you start
- Your Steam account must be **level 10+** and own the showcase you want to use.
- Each file must be **5 MB or smaller** (PNG or GIF). SSB can auto-shrink GIFs to this limit on export.
- Upload from a **web browser** on steamcommunity.com, not the Steam desktop client.

### Artwork Showcase & Featured Artwork
Repeat these steps for **each file** exported by SSB (for Artwork Showcase: main part first, then the strip).

1. Sign in on steamcommunity.com in your browser and open
   `https://steamcommunity.com/sharedfiles/edititem/767/3/`
   (Profile → Artwork → Upload Artwork, *not for a specific game*).
2. Choose the exported file.
3. **Title:** Steam requires one. Tick **Hide title** if you see it, or use an invisible character as the title — copy it with the button on the right:
   ```text
   ⠀
   ```
4. Set visibility to **Public** and accept the agreement.
5. **Before clicking Save**, open the browser console (`F12` → **Console**, or `Ctrl+Shift+J` in Chrome), paste this and press `Enter`:
   ```js
   $J('#image_width').val(1000).attr('id',''),$J('#image_height').val(1).attr('id','');
   ```
   If you get an error, use the plain-JavaScript version instead:
   ```js
   document.getElementsByName("image_width")[0].value = 1000;document.getElementsByName("image_height")[0].value = 1;
   ```
6. Click **Save and continue**.
7. Go to **Edit Profile → Featured Showcase**, pick **Artwork Showcase** (or **Featured Artwork Showcase** for a single wide image) and select your uploads in order.

> [!NOTE]
> Right after upload the artwork preview may look like a thin or squished line. That's expected — on your profile it is shown at full height.

> [!TIP]
> If you use SSB's seamless profile background, set your profile background display to **Original size** in Steam, otherwise the seam will shift.

### Workshop Showcase (5 columns)
The 5-column layout uses Steam's *Workshop* showcase, so each file is uploaded as a workshop item instead of an artwork. The community workaround is to run this in the console on the upload page before saving:
```js
$J('#ConsumerAppID').val(480),$J('[name=file_type]').val(0),$J('[name=visibility]').val(0);
```
Upload all 5 columns in order, then choose them in **My Workshop Showcase**.

> [!WARNING]
> These console commands are community workarounds, not official Steam features. Steam can change its upload page at any time and break them.

### What does the console command do?
When you choose a file, the upload page records its width and height in two hidden fields. Steam uses them to decide how to display the image — and a tall image gets cropped. The command overwrites those values with 1000×1, so Steam treats the upload as a wide image and shows your artwork at full length. Your file itself is not changed.

## ⚡ Smart GIF encoder

SSB has its own GIF encoder made for Steam showcases, where files must stay small and colors must stay accurate.

- **Static parts are stored once.** Only pixels that actually change are written to each new frame, so a showcase with one spinning logo weighs about as much as the logo animation itself.
- **Accurate colors, no flicker.** A smart 256-color palette keeps small details like icons true to color, and static elements never shimmer between frames.
- **Fits the size limit automatically.** Set a limit (e.g. 5 MB) and SSB lowers colors or frame rate until the GIF fits.
- **Seamless loops.** All animations share one loop length, so the GIF repeats without a jump.

## 🔒 Privacy

SSB runs entirely in your browser. Your images, fonts and projects are never uploaded anywhere — they are stored only in your browser's local storage and stay on your device. SSB has no accounts, no analytics and no tracking. The site is hosted on GitHub Pages and loads fonts from Google Fonts, so these services may receive standard technical data such as your IP address, as with any website.
