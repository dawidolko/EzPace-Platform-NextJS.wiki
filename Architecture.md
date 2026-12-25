# Architecture

EzPace is a Next.js static export. Everything is rendered at build time into `out/`, and GitHub Pages serves the files. There is no server, no API and no database.

## Folder structure

```text
src/
  app/
    (en)/            layout and page of the English site, at /
    (pl)/pl/         page of the Polish site, at /pl/, with its own layout in (pl)/
    csp.ts           Content-Security-Policy, delivered as a meta tag
    fonts.ts, fonts/ self-hosted font subsets with Polish letters
    global-not-found.tsx   the 404 page
    globals.css      design tokens and all styles
  components/        the page, its header and footer, and the interactive part
public/              icons, manifests, robots.txt, sitemap.xml, llms.txt, pwa.js, sw.js, a11y/, support/
docs/                pictures of the README
```

## Main modules

| File | What it does |
| --- | --- |
| [`src/components/StronaGlowna.tsx`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/StronaGlowna.tsx) | Every section of the page, for both languages |
| [`src/components/tresc.ts`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/tresc.ts) | All texts: plans, process, figures, runner stories, FAQ |
| [`src/components/pace.ts`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/pace.ts) | Pace, speed and split calculation, without any interface code |
| [`src/components/KalkulatorTempa.tsx`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/KalkulatorTempa.tsx) | The calculator form: distance and target time in, pace and splits out |
| [`src/components/SiteHeader.tsx`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/SiteHeader.tsx), [`SiteFooter.tsx`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/components/SiteFooter.tsx) | Header and footer |

![The EzPace hero with the headline set on the same ruling as a split table counted back from the finish](https://raw.githubusercontent.com/dawidolko/EzPace-Platform-NextJS/main/docs/screenshots/hero.webp)

## How a page is made

```mermaid
flowchart LR
  T[tresc.ts<br/>texts in two languages] --> S[StronaGlowna.tsx<br/>every section]
  S --> E["/ (English)"]
  S --> P["/pl/ (Polish)"]
  E --> B[next build<br/>output: export]
  P --> B
  B --> O[out/] --> H[GitHub Pages]
```

## Key decisions

- **One page component, two languages.** Each route passes its own texts to the same `StronaGlowna`, so the two versions cannot drift apart in structure.
- **One calculation, two places.** The hero and the calculator both call `computePace()`, so the printed split table and the form always agree.
- **Splits end on the goal.** `computePace()` steps through whole kilometres (every fifth one above 15 km) and then adds the exact distance, so the last row equals the target time.
- **Policy in a meta tag.** GitHub Pages cannot send response headers, so [`csp.ts`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/src/app/csp.ts) puts the Content-Security-Policy into the document.
- **Fonts from the site itself.** No request leaves the domain for a font.

See [[Deployment]] for the workflow that builds and publishes the site.
