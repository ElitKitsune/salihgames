[README.md](https://github.com/user-attachments/files/35919269/README.md)
# SalihGames (StreamPlay) — Interactive Streamer Gaming Platform

**SalihGames** is a modular, plugin-based desktop gaming platform built for live streamers and their chat communities. Viewers join games, predict outcomes with **virtual points** (no real-money gambling), earn subscriber bonuses, trigger mid-race cheers, and compete on persistent leaderboards.

---

## Architecture Overview

```text
salihgames/
├── packages/
│   ├── shared/         # Domain contracts, GamePlugin interfaces, Socket.IO typed events
│   ├── game-engine/    # Modular GameRegistry + EventBus + Horse Racing Plugin
│   └── integrations/   # Unified ChatAdapter (Twitch IRC via tmi.js, YouTube scaffold, Audience Simulator)
└── apps/
    ├── server/         # Node.js + Express + Socket.IO + SQLite (PostgreSQL-ready DatabaseAdapter)
    ├── web/            # React + TypeScript + Tailwind + shadcn/ui + Zustand + Framer Motion + HTML5 Canvas
    └── desktop/        # Electron frameless desktop studio shell
```

### Modular Plugin System
Every game extends `GamePlugin<TState>` inside `@salihgames/game-engine` and registers via `GameRegistry`:
- Zero coupling between chat adapters, virtual economy, and individual games.
- Add future games (e.g. Trivia Royale, Boss Raid, Marble Arena) by creating a new plugin folder and registering it in `GameOrchestrator`.

### Database Layer
- **Local Development / Desktop**: Persistent SQLite via `SqliteAdapter` (`node:sqlite`, WAL mode, automatic migrations).
- **Production Scale**: Clean `DatabaseAdapter` abstraction with `PostgresAdapter` scaffold ready for `DATABASE_TYPE=postgres`.

---

## Quick Start

### 1. Install dependencies
```bash
npm install
```

### 2. Run in Desktop Dev Mode (Server + React + Electron)
```bash
npm run dev:desktop
```

### 3. Or run Web Studio in Browser (Server + React)
```bash
npm run dev
```
Then open `http://127.0.0.1:5173`.

### 4. Production Build & Launch Desktop App
```bash
npm run start:desktop
```

---

## OBS Studio Browser Source Overlay
Add a Browser Source in OBS Studio pointing to:
- `http://127.0.0.1:3847/overlay` (dark gaming card)
- `http://127.0.0.1:3847/overlay?transparent=1` (transparent background)

Recommended resolution: `1280x520`.

---

## Viewer Chat Commands

| Command | Description |
| --- | --- |
| `!bet <1-6> <points\|all\|half>` | Place a virtual point prediction on a horse lane |
| `!join <1-6> [points]` | Alias for `!bet` |
| `!cheer <1-6>` | Give a live mid-race morale surge to a horse |
| `!horses` | Show current race lineup and virtual odds |
| `!points` | Check your virtual points balance and wins |
| `!daily` | Claim daily virtual points (boosted for Twitch Subscribers) |
| `!top` | Display top 3 leaderboard champions |
