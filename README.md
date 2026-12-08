# Highmere — The Borderlands

A first-person medieval valley exploration prototype, built with Three.js and Vite. The scene is assembled at runtime from procedural terrain, forest instances, hand-built stone structures, and locally generated textures; the distant valley panorama is in `public/assets`.

## Run locally

```sh
npm install
npm run dev
```

## Build for Vercel

The repository is configured as a static Vite app. Vercel can use the default settings, or:

- Build command: `npm run build`
- Output directory: `dist`

## Controls

- Click **Enter the Vale** to begin and lock the mouse.
- **WASD** to walk; **Shift** to hurry; **Space** to jump.
- Move the mouse to look around; **E** to collect the iron ration from the roadside cache.
- Press **Escape** to release the mouse, then click the scene to return.
