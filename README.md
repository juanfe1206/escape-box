# Imagine: Box 01, The Star Thief

![Imagine Box 01](assets/box-closed.webp)

Imagine is a monthly screen-free activity box for kids aged 6 to 12. Each box tells one story over 20 days, with a puzzle or a build every day. Box 01 is set in space: a thief has stolen the stars and the kids have to bring them back.

We made it as Group 5 for the IE Challenge 2026 at IE University. This repo is the project website, which ran on GitHub Pages during the challenge.

## What's inside
- `index.html`: the website, with a 3D box you can turn and an unboxing video
- `deck/`: the final pitch deck as a single HTML file
- `files/`: the print-and-play kit, the storybook, the parent guide and a flipbook

To view it, serve the folder with any static server (for example `python -m http.server`) and open `localhost:8000`. The 3D model doesn't load from a plain file.

## Tools used
- **3D:** Blender, driven through the MCP for Blender add-on, plus gltf-transform to shrink the model for the web
- **Video:** Blender (EEVEE) for the frames and ffmpeg for the captions and encoding
- **Web:** plain HTML, CSS and JavaScript, model-viewer for the 3D box, and esbuild to minify
- **Print files:** Python scripts that build HTML, printed to PDF with Edge
- **Agents:** Claude Code, which planned the work and handed the modelling, rendering, deck and site to subagents
- **Fonts:** Fraunces and Nunito
- **Other:** Canva for the team deck and Excel for the financial model
