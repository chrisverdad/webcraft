# WebCraft Studio

A responsive Vue 3 + Vite portfolio for WebCraft Studio, styled with a futuristic black and subtle green visual identity.

## Requirements

- Node.js 20.19+ or 22.12+
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (usually http://localhost:5173).

## Production build

```bash
npm run build
npm run preview
```

The production files are generated in `dist/`.

## Deploy to Vercel

The repository includes `vercel.json` for Vercel's Vite deployment defaults.

1. Import the project into Vercel.
2. Vercel will use `npm run build` and publish `dist/`.
3. Keep the framework preset set to **Vite**, or leave it on automatic detection.

You can also deploy from the Vercel CLI:

```bash
npx vercel
npx vercel --prod
```

## Customize

- `src/App.vue`: main portfolio, team members, services, project mockups, project timelines, and styling.
- Replace the sample team names and roles in the `team` array.
- Replace the sample project names, descriptions, cover images, phase descriptions, and phase images in the `projects` array.
- Replace the sample contact email in the contact section.

The project images currently use online Unsplash image URLs as temporary placeholders. Replace those URLs with your actual project image URLs or local assets when ready.
