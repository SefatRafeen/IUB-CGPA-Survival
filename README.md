# IUB: CGPA Survival

A Hollow Knight-inspired **2D action-adventure platformer** set in a ruined, post-apocalyptic Independent University, Bangladesh (IUB). Survive three distinct floors of the cursed campus, master the game engine, and fight for your CGPA.

> Built as a React + Vite + TypeScript PWA with a canvas game engine, dynamic music system, and mobile-first gamepad feel.

## Features

- Canvas-based game engine with level manager, renderer, and sprite loader
- Boss encounters via boss manager
- Dynamic music / sound engine with haptic feedback service
- PWA install support (`usePWAInstall`)
- Modular game types and touch-friendly controls

## Tech Stack

React 19, Vite 8, TypeScript, Tailwind CSS 4, Motion, Gemini (`@google/genai`), Express

## Getting Started

```bash
git clone https://github.com/SefatRafeen/IUB-CGPA-Survival.git
cd IUB-CGPA-Survival
npm install   # or: bun install
npm run dev   # http://localhost:3000
```

## Build

```bash
npm run build
npm run preview
```

## Project Structure

```
IUB-CGPA-Survival/
├── public/               # static + PWA assets
├── src/
│   ├── game/             # LevelManager, Renderer, SpriteLoader, GameEngine, BossManager
│   ├── audio/            # SoundEngine, HapticService
│   ├── pwa/              # PWA install hook
│   ├── types/            # game types
│   ├── App.tsx
│   ├── main.tsx
│   └── index.css
├── index.html
├── package.json
└── vite.config.ts
```

## License

For educational and club use. See repo files for any existing license notice.
