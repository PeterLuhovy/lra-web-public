# LRA - Laserové Rezanie

Webová stránka pre **lra.sk** - profesionálne laserové rezanie a spracovanie kovov.

## Tech Stack

- Next.js 16 (App Router)
- React 19
- TypeScript

## Štruktúra

```
src/
├── app/
│   ├── layout.tsx      # Root layout + metadata
│   ├── page.tsx        # Homepage
│   ├── sitemap.ts      # SEO sitemap
│   ├── robots.ts       # robots.txt
│   ├── services/
│   ├── contact/
│   └── blog/
├── components/
│   ├── ui/
│   └── layout/
└── styles/
    └── globals.css
```

## Spustenie

```bash
npm install
npm run dev
```

## Build

```bash
npm run build
npm run start
```
