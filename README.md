<div align="center">

# GEOFIGHT

### Geography against friends — a daily trek and real‑time map races

**[▶ Play it at geofight.io](https://www.geofight.io/)**

<img src="web/shots/home.png" alt="GEOFIGHT home screen — the red wordmark on a vintage atlas with Daily Trek, Start a lobby and Play solo" width="760" />

</div>

GEOFIGHT is a browser game about naming places on a map before the clock runs
out. Play a **daily solo trek** across the world, or spin up a room and **race a
friend** to fill in more countries than they can. The server is authoritative
and never ships the answer list to the client, so the only way to win is to
actually know your geography.

> The app is **GEOFIGHT**; this repository is `geooff`. It splits into two
> independently deployed pieces — a static web client and a long‑lived
> real‑time game server.

---

## Screenshots

<table>
  <tr>
    <td width="50%">
      <img src="web/shots/daily-journey.png" alt="Daily Trek journey select — routes drawn across the atlas toward the day's destination" /><br/>
      <b>Daily Trek — read the terrain.</b> Pick a short, winding or long road to the day's destination. The wager is made <i>before</i> you play.
    </td>
    <td width="50%">
      <img src="web/shots/daily-play.png" alt="Daily Trek in play — a prompt, a feed-the-clock timer and a points/gold HUD over the world map" /><br/>
      <b>Daily Trek — name against the clock.</b> Each correct country lights up the map and buys you more seconds. A stall is lethal.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="web/shots/daily-recap.png" alt="Daily Trek recap — STRANDED, 120 points, per-prompt breakdown and a synthetic percentile" /><br/>
      <b>Daily Trek — recap &amp; share.</b> Lived or died, points, gold and a spoiler‑free shareable grid at the end of the run.
    </td>
    <td width="50%">
      <img src="web/shots/lobby.png" alt="Multiplayer lobby — room code, four seats and pickers for mode, set and time limit" /><br/>
      <b>Lobby.</b> Share a room code, pick a mode (Race / Last Standing / Gauntlet / Showdown), a set, and a time limit, then ready up.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <img src="web/shots/versus-match.png" alt="Two-player race — your world map beside your opponent's, countries filling in each player's colour" /><br/>
      <b>Versus race.</b> Your map and your opponent's, side by side, filling live in each player's colour as you both type.
    </td>
    <td width="50%">
      <img src="web/shots/game-over.png" alt="Game over screen — You win! with both players' final scores and a rematch button" /><br/>
      <b>Game over.</b> A winner is declared at the final whistle — then rematch straight back into the lobby.
    </td>
  </tr>
</table>

---

## Game modes

| Mode | Players | How it plays |
| --- | --- | --- |
| **Daily Trek** | Solo | One seeded set of 5 prompts per day, played as a push‑your‑luck journey. Pick a road, name countries to feed the clock and travel toward a fixed destination, banking gold at landmarks. Arrive and keep the gold; fall short and lose it. One attempt per day. |
| **Race** | 2 players or solo | The classic: both players name as many items as they can against one shared timer. Most items wins. |
| **Last Standing** | 2+ players | Turn‑based elimination. Name a valid item to pass the turn; let the per‑turn clock hit zero and lose a life. Last player with lives left wins. |
| **Gauntlet** | 2+ or solo | Prompt‑survival. Each round poses a prompt ("countries that border France"); players alternate naming items that satisfy it until one can't. |
| **Showdown** | 2+ players | A prompt per round with answers kept hidden from opponents — the fewest valid answers loses. |

**Sets** you can play over: World countries, US states, and regional maps —
Europe, Africa, Asia, Middle East and the Americas.

---

## How it works

- **The server is authoritative.** Answer validation happens server‑side against
  a secret accepted‑answer list; the client never receives the answer set
  (anti‑cheat). Matching is an O(1) normalized lookup, so `"USA"`,
  `"united states"` and `"Côte d'Ivoire"` all resolve.
- **Real‑time by design.** Both players act simultaneously and see each other's
  progress live over typed Socket.IO. The server owns the countdown and the
  round timer via an authoritative `endsAt` timestamp.
- **Reconnection is first‑class.** A dropped socket (refresh, wifi blip, phone
  sleep) doesn't lose your seat: a secret `reconnectToken` re‑attaches you to
  the running match and a full state snapshot rebuilds your map.
- **Maps are SVG.** Countries are `<path>` elements keyed by ISO code; a correct
  guess just sets a fill. Crisp at any zoom, with free pan/zoom per map.
- **Daily Trek is stateless REST** (`GET /daily`, `POST /daily/answer`,
  `POST /daily/finish`) — the server owns validity and scoring, the client owns
  the feed‑the‑clock timer. Progress is kept in `localStorage` until accounts
  land.

---

## Tech stack

| Layer | Choice |
| --- | --- |
| **Web** | Vite + React 19 (SPA), React Router, Tailwind CSS v4, `socket.io-client`, `@svg-maps` world/USA maps, `react-zoom-pan-pinch`. Share‑card images rendered with `satori` + `sharp`. |
| **Server** | Node + TypeScript, Express (HTTP) and typed Socket.IO (WebSocket). In‑memory game rooms; a static, aliased country list for matching. Supabase wired for the Phase 2 daily leaderboard. |
| **Tests** | Vitest on both sides, plus a web integration suite. |
| **Deploy** | Web → Vercel (`web/vercel.json`). Server → Fly.io (`server/fly.toml`, `server/Dockerfile`). |

---

## Getting started

Requirements: **Node 18+** and npm. The web client and the game server run as
two processes.

**1. Start the game server** (port `3001`):

```bash
cd server
npm install
npm run dev
```

**2. Start the web client** (port `5173`) in a second terminal:

```bash
cd web
npm install
npm run dev
```

Open <http://localhost:5173>. The client connects to the server at
`VITE_WS_URL` (default `http://localhost:3001`); set that env var to point at a
different backend. The same server also serves the Daily Trek's REST endpoints.

---

## Configuration

Both pieces ship a `.env.example` — copy it to `.env` (both are gitignored) and
fill in what you need. Everything has a sensible default, so the app runs with
no configuration at all.

**Web** (`web/.env`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `VITE_WS_URL` | `http://localhost:3001` | Where the client reaches the game server (Socket.IO **and** the Daily Trek REST routes). Use `wss://…` in production. |

**Server** (`server/.env`)

| Variable | Default | Purpose |
| --- | --- | --- |
| `PORT` | `3001` | HTTP + WebSocket port. |
| `SUPABASE_URL` | — | Phase 2 daily leaderboard. Leave blank to run offline with a synthetic percentile. |
| `SUPABASE_SERVICE_KEY` | — | Supabase service‑role key — **server‑only**, bypasses RLS. Never expose it to the client. |
| `DAILY_ADMIN_TOKEN` | — | When set, mounts the `/daily/admin/*` Trek Builder routes, gated behind an `x-admin-token` header. Leave blank in production so no admin surface exists. |

---

## Testing

Both sides run on [Vitest](https://vitest.dev/):

- **Server** — `npm test` covers the pure matching/scoring logic: answer
  normalization, alias resolution, timer clamping and winner determination.
- **Web** — `npm test` for component/unit tests; `npm run test:integration`
  spins up the real game server in‑process and drives a full match over it.
- **Shared‑protocol invariant** — `shared/protocol.ts` and `shared/geo.ts` are
  mirrored byte‑for‑byte into both the server and the web client, and
  [CI](.github/workflows/ci.yml) fails on any drift. If you touch the protocol,
  update all three copies.

CI runs the mirror check plus typecheck, lint, tests and a build for both
packages on every push.

---

## Scripts

**Server** (`cd server`)

| Script | Does |
| --- | --- |
| `npm run dev` | Dev server with reload (`tsx watch`). |
| `npm run build` | Compile TypeScript to `dist/`. |
| `npm start` | Run the compiled server. |
| `npm test` | Vitest unit tests (matching, scoring, timers, winner logic). |
| `npm run typecheck` | Type‑check with no emit. |

**Web** (`cd web`)

| Script | Does |
| --- | --- |
| `npm run dev` | Vite dev server. |
| `npm run build` | Type‑check and build to `dist/`. |
| `npm run preview` | Serve the production build locally. |
| `npm test` | Vitest component/unit tests. |
| `npm run test:integration` | Web integration suite. |
| `npm run lint` | Oxlint. |

---

## Project structure

```
geooff/
├── web/        # Vite + React single-page client
│   ├── src/
│   │   ├── pages/        # Home, Lobby, Match, DailyDive, Builder
│   │   ├── features/     # match, daily, builder
│   │   ├── components/   # maps, inputs, score bars, timers
│   │   └── lib/          # socket, session, protocol (mirror)
│   └── shots/            # screenshots used in this README
├── server/     # Node + Express + Socket.IO authoritative game server
│   └── src/
│       ├── index.ts      # HTTP + Socket.IO wiring
│       ├── matching.ts   # pure answer matching / scoring (tested)
│       ├── rooms.ts       # in-memory room & seat state
│       ├── lastStanding.ts, showdown.ts, daily/  # mode engines
│       └── data/          # country lists + aliases
├── shared/     # protocol + geo shared between web and server
├── supabase/   # migrations (Phase 2 leaderboard)
└── docs/       # plan, requirements and mode specs
```

---

## Documentation

Design notes and per‑mode specs live in [`docs/`](docs/) — start with
[`docs/plan-and-requirements.md`](docs/plan-and-requirements.md) for the
architecture and the core game loop, then the mode expansion and Daily Dive
requirements for the newer modes.

---

## License

**Proprietary — all rights reserved.** This repository is source‑available for
viewing only. You may not use, copy, modify, or distribute it without prior
written permission. See [LICENSE](LICENSE).
