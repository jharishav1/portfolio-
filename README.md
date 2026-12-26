# Rishav Kumar Jha — Portfolio

A chapter-based portfolio built with Next.js App Router, TypeScript and SCSS.

## Run locally

Install Node.js 20 or later, then run

```sh
npm install
npm run dev
```

Open http://localhost:3000. The printable profile is available at /resume.

## Checks and production

```sh
npm run lint
npm run typecheck
npm run build
npm run start
```

## Structure

- `app/` contains the home page, profile data and printable resume.
- `components/` contains navigation, motion, project visuals and interactive studies.
- `styles/` contains the global reset, variables and mixins.
- `shaders/` contains the chrome and project-hover GLSL shaders.
- `public/images/` contains the supplied personal photographs.

Edit `app/profile.ts` to update skills, project descriptions, links and learning records. The home page also contains narrative copy and journey milestones.

The hero is server-rendered and remains visible immediately. The optional prologue opens on request. Motion can be switched off in the header, and reduced-motion preferences are respected by default. WebGL loads after initial paint on capable desktop devices and falls back to static framing on smaller or low-power devices. Project illustrations are original schematic studies because project screenshots were not supplied. External project links are limited to the links provided in the profile.
