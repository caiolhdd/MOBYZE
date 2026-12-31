# Mobyze: website and phone catalogue

[![CI](https://github.com/caiolhdd/MOBYZE/actions/workflows/ci.yml/badge.svg)](https://github.com/caiolhdd/MOBYZE/actions/workflows/ci.yml)

English · [Português](README.pt-BR.md)

The Mobyze home page (websites and apps) and, in the same deploy, a client site: **CHIQ CELL**, at `/chiqcell`. It is a phone catalogue with search, filters, comparison and quotes over WhatsApp.

**TypeScript · React · Vite · Tailwind CSS · Vitest · Playwright · GitHub Actions**

- **Two isolated sites in one deploy.** Each route downloads only its own code, CSS and theme.
- **Search and filters live in the URL**, and the catalogue data is validated against a schema.
- **The catalogue editor exists only in development** and stays out of the production build.
- **CI** runs type checks, unit tests, the build, and end-to-end tests against the production build.

## Run

```bash
npm install
npm run dev      # development
npm run build    # checks types and writes dist/
npm test         # unit tests (Vitest)
npm run test:e2e # end-to-end tests (Playwright) against the production build
```

## How the two sites stay apart

| Path | Site |
|---|---|
| `/` and any other | Mobyze |
| `/chiqcell`, `/chiqcell/...` | CHIQ CELL |

`src/main.tsx` reads the path (`src/rotas.ts`) and loads **only** the chunk of the requested site. Each site has its own CSS and Tailwind config, so the themes don't leak into each other. Routing happens on the client because the host falls back to `index.html`, and the end-to-end tests check this on the production build.

Setup details, folder structure and how to edit the catalogue are in the [Portuguese README](README.pt-BR.md). Design decisions are in [`DESIGN.md`](DESIGN.md) (in Portuguese).
