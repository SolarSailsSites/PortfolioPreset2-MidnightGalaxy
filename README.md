# PortfolioPreset2-MidnightGalaxy

A multi-tab commission portfolio and bio template built with vanilla HTML, CSS, and JavaScript. Designed as a lightweight, watermark-free alternative to Carrd that runs smoothly on both older phones and desktop browsers.

**Live Demo:** [[Live Demo URL](https://solarsailssites.github.io/PortfolioPreset2-MidnightGalaxy/)]  

## How It Works

- **5-Tab Portfolio Layout:** Organizes content into **About**, **TOS**, **Price**, **Gallery**, and **Reviews** tabs inside a single glassmorphic card without clipping or page reloads.
- **Responsive Mobile & Desktop Scaling:** Uses auto-scaled tab buttons (`0.55rem` on small screens, `0.75rem` on desktop) and a CSS grid that shifts from 2 columns on mobile to 3 columns on desktop for artwork and review thumbnails.
- **256x144 Canvas Engine:** Renders the animated pixel-art background onto a downscaled HTML5 canvas (`ImageData` buffer) and upscales it with `image-rendering: pixelated` to keep CPU and battery usage low on older mobile hardware.
- **Locked 60 FPS Loop:** Uses a `requestAnimationFrame` delta-time accumulator with frame-spike clamping so animations stay consistent across different screen refresh rates.
- **Smart UI & Lightbox Controls:** Includes an in-card image modal for inspecting artwork and reviews up close, automatic copyright footer hiding on visual tabs (`Gallery` and `Reviews`), and a focus toggle (click the background or press `Space`, `Esc`, or `H` to hide the card).
- **Custom Icon:** Browser tab icon drawn by hand in Aseprite.

## Files

- `index.html` - Page layout, 5-tab portfolio sections, and image modal
- `style.css` - Glasscard styling, responsive 2/3-column grid, and mobile tab scaling
- `script.js` - Procedural background renderer, 60 FPS loop, tab/footer switching, and modal logic

---
© 2026 SolarSailsSites. All Rights Reserved. Please keep the footer credit intact and do not resell or redistribute the raw code.
