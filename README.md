# Kana Landing

A landing page for Kana, a Web3 platform for perpetual trading and cross-chain swaps.

## Sections

Hero, perpetual trading, swap, developers, partners and footer. The sections fade in as you scroll.

The swap panel is a design preview. It doesn't connect to a wallet or make trades.

## Tech stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS v4, Motion and Lucide icons.

## Run it

```bash
git clone https://github.com/thedirtyastro/kana-landing-nw.git
cd kana-landing-nw
npm install
npm run dev        # http://localhost:3000
```

| Command | What it does |
| --- | --- |
| `npm run dev` | Starts the development server |
| `npm run build` | Creates a production build |
| `npm start` | Serves the production build |

The build needs internet access, because it downloads fonts from Google.

## Project structure

```
app/page.tsx        Order of the sections
app/components/     Page sections, swap panel and buttons
app/assets/         Images and icons
app/globals.css     Global styles
```
