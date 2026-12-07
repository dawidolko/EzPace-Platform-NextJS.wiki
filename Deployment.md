# Deployment

The site is a static export published to GitHub Pages at **https://ezpace.dawidolko.pl**. The domain is in the root [`CNAME`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/CNAME) and in [`public/CNAME`](https://github.com/dawidolko/EzPace-Platform-NextJS/blob/main/public/CNAME).

## Workflow: `deploy.yml` (Deploy EzPace)

- **Triggers:** push to `main`, `workflow_dispatch`
- **Node:** 20
- **Job `build`:**
  1. `npm ci`, `npm run typecheck`, `npm run build`
  2. Checks that `out/index.html` exists and contains the `main-content` landmark
  3. Copies `CNAME` into `out/`, adds `out/.nojekyll` and force-pushes `out/` to the `gh-pages` branch
  4. Uploads `out/` as a Pages artifact
- **Job `deploy`:** `actions/deploy-pages@v4`, with `continue-on-error: true`

The workflow publishes both ways on purpose: if the repository's Pages source is "GitHub Actions" the `deploy` job publishes the site, and if it is "Deploy from a branch" the `gh-pages` branch does. The workflow cannot read that setting, so it covers both.

## Environment variables

None. The project reads no environment variables and needs no secrets beyond the built-in `GITHUB_TOKEN`.
