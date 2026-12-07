# FAQ

### Which language is at the root?
English is served at `/` and Polish at `/pl/` (`src/app/(en)/page.tsx` and `src/app/(pl)/pl/page.tsx`).

### `npm run lint` does not work. Why?
The script calls `next lint`, which Next.js 16 no longer provides, and ESLint is not in `devDependencies`. Use `npm run typecheck` (the CI gate) instead.

### Can I use `npm run start`?
`next start` serves a server build, but this project uses `output: 'export'`. Preview the export with `npm run build && npm run serve`.

### How exact is the pace calculator?
`src/components/pace.ts` divides the target time by the distance and adds the leftover distance as the last split, so the final row equals the goal. The README gives two checks: a 2:00 half marathon is 5:41/km at 10.5 km/h, and a 4:30 marathon is 6:24/km at 9.4 km/h.

### Why is the Content-Security-Policy a meta tag?
GitHub Pages cannot set response headers, so `src/app/csp.ts` is rendered as a meta tag. It allows `'unsafe-inline'` scripts because the static export inlines its hydration payload.

### Why does the site keep working offline?
`public/sw.js` is a service worker: pages are fetched network-first with the cache as a fallback, and hashed build assets are served cache-first. To drop old caches, bump `VERSION` in `sw.js`.

### Why does the workflow push to `gh-pages` and also deploy an artifact?
So the site publishes whichever Pages source the repository uses. See [[Deployment]].
