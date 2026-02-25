# Sriharsha Rangabhatla — Product Thinking Portfolio

10 deep-dive case studies in product strategy, metrics, RCA, UX, and AI.

## Stack
- React 19 + TypeScript
- Vite 6
- Tailwind CSS v4
- Motion (Framer Motion)
- Recharts
- Lucide React

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Build

```bash
npm run build
npm run preview
```

## Deploy to Vercel

1. Push this repo to GitHub
2. Import the repo in [Vercel](https://vercel.com/new)
3. Vercel auto-detects Vite — no config needed (vercel.json handles SPA routing)
4. Deploy

## Structure

```
src/
  App.tsx                    # Main app — 3-layer navigation
  data/
    caseStudies.ts           # All 10 case studies with full content
  components/
    FrameworkVisualizer.tsx  # Recharts visualizations per case
  main.tsx
  index.css
public/
  ddb2269e-...jpg            # Profile photo
```

## Navigation Architecture

- **Layer 1** — Stacked card carousel on landing (swipe / arrow navigation)
- **Layer 2** — Snapshot modal with research + key sections on card click
- **Layer 3** — Full story page slides in from right on "Read the Full Story →"
