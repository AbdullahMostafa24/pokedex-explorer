# Pokédex Explorer

A Pokémon browser built with Next.js (App Router). It is the first project of my frontend portfolio, built to practice server rendering, caching and revalidation, data fetching, and loading and error handling.

https://pokedex-explorer-theta.vercel.app/

**Live demo:** [Pokédex Explorer](https://pokedex-explorer-theta.vercel.app/)

## Tech stack

- [Next.js](https://nextjs.org/) (App Router) with React Server Components
- TypeScript
- Tailwind CSS v4 and [shadcn/ui](https://ui.shadcn.com/)
- [Zod](https://zod.dev/) for validating API responses
- Data from [PokéAPI](https://pokeapi.co/) (free, no API key)
- pnpm, ESLint, GitHub Actions (CI), Vercel (hosting)

## Getting started

### Requirements

- Node.js 26.6
- pnpm 12.9

### Run locally

```bash
git clone <your-repo-url>
cd <repo-folder>
pnpm install
pnpm dev
```

Open <http://localhost:3000>.

No environment variables are needed for now, because PokéAPI requires no key.

### Scripts

| Command          | What it does                      |
| ---------------- | --------------------------------- |
| `pnpm dev`       | Start the development server      |
| `pnpm build`     | Create a production build         |
| `pnpm start`     | Run the production build locally  |
| `pnpm lint`      | Run ESLint                        |
| `pnpm typecheck` | Run the TypeScript compiler check |

Before opening a pull request, run:

```bash
pnpm lint && pnpm typecheck && pnpm build
```

## Project structure

```
src/
  app/                  # routes, layouts, loading/error files (thin; compose features)
  components/ui/        # shadcn/ui primitives
  features/
    pokemon/
      api.ts            # server-only data fetching with Next.js caching
      schemas.ts        # Zod schemas and types
      utils.ts          # helpers that are safe on server and client (e.g. image URLs)
      components/       # PokemonCard, PokemonGrid, skeleton
  lib/                  # shared utilities
```

Rules of thumb:

- `app/` only composes features; logic lives in `features/`.
- Files that must never reach the browser import `server-only`.
- `"use client"` is added only to the small components that need interactivity.

## Key decisions

- **Next.js full-stack, no separate backend.** The data comes from a public API, so Server Components and Route Handlers are enough.
- **Validate at the boundary.** Zod parses every API response, so the UI only sees clean, typed data.
- **Cache the API calls.** Pokémon data rarely changes, so server fetches use `revalidate` (24 hours) and cache tags. This also respects PokéAPI's fair-use policy.
- **Cards need no extra requests.** The list endpoint gives names and URLs, and the Pokémon id is in the URL, so the image can be built from the id without per-Pokémon calls.
- **Images with `next/image`.** Remote hosts must be allowed in `images.remotePatterns` in `next.config.ts`.

## Workflow

Every change goes through: feature branch, pull request, CI and Vercel preview, merge, then verify production. `main` is protected, so direct pushes are rejected.

CI (GitHub Actions) runs lint, typecheck and build on every pull request.

## Troubleshooting

**`fetch failed` / `ECONNRESET` in the terminal, but the API works in the browser**
Node's connection to `pokeapi.co` is being blocked by something on the local network (DNS, IPv6, VPN, firewall or antivirus). Things to try:

- Prefer IPv4: `NODE_OPTIONS=--dns-result-order=ipv4first pnpm dev` (PowerShell: `$env:NODE_OPTIONS="--dns-result-order=ipv4first"; pnpm dev`)
- Change the system DNS to `1.1.1.1` and `8.8.8.8`, then flush the DNS cache
- Use a VPN or switch networks
- Develop against mock data (MSW) and test the real API on Vercel preview deployments

## Roadmap

- [x] Project setup, GitHub repo, Vercel deploy, CI, branch protection
- [ ] Data layer (PokéAPI, Zod, caching)
- [ ] Grid UI with loading, error and empty states
- [ ] URL-driven search and pagination
- [ ] Detail page with dynamic metadata
- [ ] Filter by type
- [ ] Favorites and compare
- [ ] Performance pass and write-up

## Data and credits

Pokémon data and artwork come from [PokéAPI](https://pokeapi.co/). Pokémon and Pokémon character names are trademarks of Nintendo. This is a non-commercial learning project.
