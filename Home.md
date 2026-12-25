# EzPace

![EzPace: a picture of the project above a band with its logo, its name and ezpace.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/EzPace-Platform-NextJS/images/banner.jpg)

EzPace is a portfolio project: a one-page product site for a running coach, designed as a printed race-day sheet (split tables, a plan ledger and a race bib on manila paper). The premise is that a training plan is counted back from the race date, and the hero shows this literally with a split table that runs from the finish line back to 0 km.

There is no backend and no database. The site is a Next.js static export served by GitHub Pages; the pace calculator runs entirely in the browser.

**Live site:** https://ezpace.dawidolko.pl

## Features

- Pace calculator: pick a distance and a target time, get pace per kilometre, speed and a full split table, recalculated as you type
- Splits land on whole kilometres plus the leftover distance, so the last row always matches the goal (for example the final 0.0975 km of a half marathon)
- Sections for three training plans, the coaching process, runner results and a FAQ
- CSS-only FAQ using `<details>` and `<summary>`
- English at `/`, Polish at `/pl/`
- Self-hosted font subsets with Polish coverage, an accessibility panel, a service worker with an offline fallback and an "Install app" button (PWA)

![The pace calculator showing pace, speed and a split table](https://raw.githubusercontent.com/dawidolko/EzPace-Platform-NextJS/main/docs/screenshots/kalkulator.webp)

![The three training plans as rows of a ledger, led by their length in weeks](https://raw.githubusercontent.com/dawidolko/EzPace-Platform-NextJS/main/docs/screenshots/plany.webp)

## Code layout

| Path | Role |
| --- | --- |
| `src/app/(en)/`, `src/app/(pl)/pl/` | The two language routes with metadata and JSON-LD |
| `src/components/pace.ts` | Pure pace, speed and split calculation, shared by the hero and the calculator |
| `src/components/KalkulatorTempa.tsx` | The calculator form |
| `src/components/StronaGlowna.tsx` | Every section of the page, used by both languages |
| `src/components/tresc.ts` | All copy in both languages |
| `src/app/globals.css` | Design tokens and the visual system |
| `src/app/csp.ts` | Content-Security-Policy delivered as a meta tag |

## Tech stack

- Next.js 16 (App Router, `output: 'export'`), React 19
- TypeScript 5, Tailwind CSS 4 (`@tailwindcss/postcss`)
- GitHub Actions and GitHub Pages

## Pages

- [[Getting Started|Getting-Started]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]
