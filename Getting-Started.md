# Getting Started

## Prerequisites

- Node.js 20 or newer (the README states 20+, CI uses Node 20)
- npm 10 or newer

## Clone and install

```bash
git clone https://github.com/dawidolko/EzPace-Platform-NextJS.git
cd EzPace-Platform-NextJS
npm install
```

## Commands

```bash
npm run dev         # next dev, http://localhost:3000
npm run typecheck   # tsc --noEmit
npm run build       # static export into out/
npm run verify      # typecheck + build
npm run serve       # serve out/ with npx serve
```

`package.json` also defines `start` (`next start`) and `lint` (`next lint`); see the [[FAQ]] for why neither is useful here.

There are no automated tests in this repository.
