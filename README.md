# 3D Developer Portfolio Website

Builds a 3D developer portfolio site with React TypeScript Three.js GSAP and WebGL animations.

**Status:** Working prototype | **Stack:** React, TypeScript, Three.js | **Run:** `npm run dev`

[What It Does](#what-it-does) · [Quickstart](#quickstart) · [Project Structure](#project-structure)

## What It Does

* **3D scene:** Renders an interactive character scene with Three.js and WebGL through React Three Fiber components in `src/components/Character/`.
* **Motion:** Drives scroll and entrance animation with GSAP utilities in `src/components/utils/`.
* **Sections:** Presents hero, about, career, education, work, notable projects, and contact sections as separate React components.
* **Content config:** Keeps name and profile details in `src/config.ts` so the site text can be updated in one place.

## Quickstart

```bash
npm install
npm run dev
```

Build the production bundle with `npm run build` and preview it with `npm run preview`. Both scripts are defined in `package.json`.

## Project Structure

```text
index.html              Page shell and title
src/main.tsx            Application entry point
src/App.tsx             Root component and routing
src/config.ts           Name and profile configuration
src/components/         Page sections and shared interface parts
src/components/Character/  Three.js character scene
src/pages/              Works and play pages
src/data/               Scene data
public/                 Images, models, audio, and video assets
api/chat.js             Chat endpoint
package.json            Scripts and dependencies
```

The project is available under the MIT License. See `LICENSE` for the full text.

Built by Aravind Kumar. More systems at github.com/stack-overflow-survivor

Part of a public AI engineering portfolio covering serving, agents, retrieval, and evaluation.
