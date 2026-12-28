# One-Phone Party Pack

A mobile-first, completely offline-capable party game collection for 2–12 players sharing a single phone in the same room. Built with zero external runtime dependencies, synthesized Web Audio API sound effects, Screen Wake Lock support, haptics, a **UK 10+ Family / All Ages (13+)** question pack switch, and a persistent **Party Leaderboard** tracking every game.

## Games Included

1. **Secret Word Imposter** — Social deduction with 320+ UK 10+ words across 8 categories (346 in All Ages), press-and-hold secret reveals, random first speaker, and discussion timer.
2. **Ticking Bomb** — Fast-paced hot potato with 120+ UK prompts, accelerating heartbeat ticks, unpredictable pass-direction alerts (`REVERSE` / `SKIP NEXT`), and detonation strikes.
3. **Blind Timer** — Stop the clock closest to the hidden target with Single Round or Best-of-3 tournaments, fading progress bar, and optional Distraction Questions.
4. **5-Second Panic** — Name 3 things before the 5.0-second countdown bar runs out, with 120+ prompts and target-score or endless modes.
5. **First to Shout** — Host mode flashing a weighted random letter (skipping Q, X, Z) and 110+ categories with instant one-tap player scoring and undo.
6. **The Yes/No Hot Seat** — Rapid-fire interrogation with 110+ trap questions, tap-to-cycle cards, and a full-width buzzer.

## Local Development

```bash
npm install
npm run dev
```

Open `http://localhost:3000` on your computer or phone.

## Build for Production

```bash
npm run build
```

The standalone built app is output to `dist/index.html` (and `/index.html` itself can also be opened directly offline in any browser).

## Deploy to Vercel

1. Push this repository to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import your GitHub repository.
3. Keep the detected **Vite** preset (`vercel.json` is already configured with `npm run build` and `dist` output) and click **Deploy**.
4. No environment variables are required—the app runs 100% client-side with `localStorage`.
