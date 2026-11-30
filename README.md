# Midnight Gospel 3D

An immersive WebGL 3D simulator and interactive narrative engine, built with React Three Fiber. Nine episodic levels plus a hub, with physics, positional audio, and an AI-driven dialogue service.

## What's in it

**Rendering** — React Three Fiber scene graph with `@react-three/drei` helpers, postprocessing effects, and `@react-three/rapier` for physics.

**State** — Zustand stores (`useDialogueStore`, `useLevelStore`) hold dialogue and level state outside the React tree.

**Content** — `src/levels/` is organised by episode (`Episode1`–`Episode9`) plus a `Hub`, each level self-contained. `src/components/scene/` holds the 3D pieces, `ui/` the React overlays and HUD, `audio/` positional dialogue audio.

**AI** — `src/services/gemini.ts` drives the AI integration.

**Entry point** — `src/App.tsx` checks WebGL support and mounts the `<Canvas>` with global providers.

## Tech stack

React 18 · React Three Fiber · Three.js · Zustand · Framer Motion · Rapier physics · Vite · Vitest + Playwright · deployed on Vercel

## Running it

```bash
npm install
npm run dev      # Vite dev server
npm test         # Vitest unit tests
npm run test:e2e # Playwright
```

## Status

A playable simulator at v1.0.0. Note the dependency set is materially behind upstream — Three.js, React Three Fiber, Vite and React all have newer majors available, so this is not on current tooling. See `REPORT.md` for the full dependency audit.
