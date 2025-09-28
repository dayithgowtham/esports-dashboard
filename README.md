# Esports Dashboard (Next.js + Tailwind)

A responsive, dark-mode enabled web application showing a unified esports dashboard (using local mocked data only):

- Top-tier players across games (Valorant, CS2, Dota 2, LoL, Fortnite)
- Upcoming & ongoing tournaments with live status and streams
- Filter/search by game, region, and tier; search by player
- Real-time updates via SWR polling (15s) with mocked API endpoints

## Tech
- Next.js App Router
- Tailwind CSS
- SWR for lightweight real-time revalidation
- next-themes (hookless toggle here for simplicity)

## Getting Started
1. Install dependencies:
   ```bash
   npm install
   ```
2. Run the dev server:
   ```bash
   npm run dev
   ```
3. Open http://localhost:3000

## Structure
- `app/` — App Router pages and global layout
- `components/` — Reusable UI components (`PlayerCard`, `TournamentCard`, `Filters`)
- `lib/` — Types and mocked sample data
- `pages/api/` — Deprecated. Endpoints return 410 Gone; the app uses local mocked data from `lib/sampleData.ts`.

## Data Source
The dashboard uses TypeScript types in `lib/types.ts` and mocked sample data in `lib/sampleData.ts`. You can edit these to customize the demo content.

## Replace with Real APIs
Swap logic inside `pages/api/*.ts` with calls to real esports APIs. Keep the response shapes consistent with `lib/types.ts` for minimal UI changes.

## Notes
- Dark mode is toggled by adding/removing the `dark` class on `<html>`; persisted via localStorage.
- Tailwind scans `app/`, `components/`, `pages/`.
