# Model Viewer

A lightweight, browser-based 3D model viewer by **PeppermintGrave**.

**Live website:** https://peppermintgrave.github.io/Model-Viewer/

## Features

- Real-time 3D model preview powered by [Three.js](https://threejs.org/)
- Import **GLB, GLTF, OBJ, STL, PLY, FBX, DAE, 3MF, and AMF** files
- Open ZIP archives containing a model and its supporting assets, such as textures, `.mtl`, and `.bin` files
- Orbit, zoom, and pan around the model
- Auto-rotate, fit-to-view, and front-view controls
- Wireframe and opaque-material options
- Grid, axes, and background controls
- Export the current viewport as `Model_Screenshot.png`
- Responsive, minimal interface with a gold, silver, and crimson theme

## How to use

1. Visit the [Model Viewer website](https://peppermintgrave.github.io/Model-Viewer/).
2. Select **Open Model** or drag a supported model/ZIP file into the viewer.
3. Use your mouse or touchscreen to inspect the model.
4. Select **Screenshot** to save the current view as a PNG image.

### Controls

| Action | Control |
|---|---|
| Rotate | Drag |
| Zoom | Scroll / pinch |
| Pan | Right-click and drag |
| Fit model | Fit |
| Return to front view | Front |
| Automatic rotation | Rotate |
| Capture image | Screenshot |

## Run locally

Download or clone this repository, then open `index.html` through a local web server. The viewer imports Three.js and JSZip from CDNs, so an internet connection is required.

## GitHub Pages deployment

1. Keep the main HTML file in the repository root and name it `index.html`.
2. Open **Settings → Pages** in the GitHub repository.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then save.
5. Once GitHub Pages has deployed the site, visit:

   **https://peppermintgrave.github.io/Model-Viewer/**

## Notes

- Model files are processed in the browser; this viewer does not upload them to a model-hosting server.
- Three.js and JSZip are loaded from public CDNs.
- Very large models may require more memory or graphics performance than some devices can provide.
- Support for external assets depends on the files and paths included with the model. For best results, keep related model files and textures together in the ZIP archive.

## Socials

- [YouTube](https://www.youtube.com/@PeppermintGraveYT?sub_confirmation=1)
- [Roblox](https://www.roblox.com/users/10386561732/profile)
- [Twitch](https://www.twitch.tv/peppermintgrave)
- [Discord](https://discord.com/users/1487251721486078153)

---

© 2026 **PeppermintGrave**. All rights reserved.
