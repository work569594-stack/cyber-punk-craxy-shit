# ROOT ACCESS : 07

An interconnected, cyberpunk-styled digital universe that combines an interactive OS terminal, a 3D **Ghostnet** network you explore node by node, and a **Blackbox** incident investigation board. You dig through files, connect evidence, unlock deeper layers, and eventually reach one of five endings.

> Dark, terminal-green, CRT-flavoured UI with a procedural soundtrack that changes as you move between areas.

---

## Highlights

- **Persistent terminal** with a command catalog and a virtual filesystem (`/root`, `/system`, `/archives`, `/personnel`, `/ghostnet`, `/blackbox`, `/recovery`, `/restricted`, `/observatory`, `/unknown`, `/void`). New commands and directories unlock as your access level rises.
- **Ghostnet**: a 3D network map (Three.js) split into regions. Discover, trace and connect nodes; some are hidden until you earn access.
- **Blackbox**: a drag-and-link evidence board for building connections and finding contradictions between records.
- **Archive, Memory Vault, Redacted Room, Null Space and ROOT-07**: deeper areas gated behind access levels, missions and puzzles.
- **UNKNOWN PROCESS**: an in-world entity you can talk to. It uses Gemini when an API key is configured and falls back to deterministic replies when it is not, so the game works with no key at all.
- **Live Signals**: real external data (USGS earthquakes, spaceflight news, Reykjavik weather) pulled in as in-world "signals".
- **Five endings**: `OBSERVER`, `OPERATOR`, `GHOST`, `ROOT`, `UNRESOLVED`.
- **Dossier**: an end-of-session report of what you found.
- **Save anywhere**: progress is stored locally in IndexedDB and can sync to the cloud after Google sign-in.
- **Admin CMS**: admins can publish "universe overrides" (extra content) from inside the app.

## Screens

| View | Code | What it is |
|---|---|---|
| The Core | `SYS` | Home shell and system status |
| Ghostnet | `nodes` | 3D network exploration |
| Blackbox | `0917` | Evidence board and investigation |
| Archive | `DIR` | File browser for unlocked directories |
| Observatory | `MHZ` | Signal observation |
| Memory Vault | `12` | Recovered memories |
| Redacted | `SEC` | Restricted records |
| Null Space | `090` | Late-game area, access-gated |
| ROOT-07 | `/07` | Final area, access-gated |
| Live Signals | `EXT` | Real-world data feed |
| Dossier | `RPT` | Session report |
| CMS | `ADM` | Admin content tools |

## Tech stack

- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS 4, Motion, lucide-react
- **3D:** Three.js
- **State:** Zustand (`src/engine/worldStore.ts`)
- **Audio:** Web Audio API (`src/audio/soundEngine.ts`)
- **Backend:** Express server run through `tsx` (`server.ts`), which also hosts Vite in development
- **AI:** `@google/genai` (server side only, the key never reaches the browser)
- **Cloud:** Firebase Auth (Google sign-in) and Firestore, with rules in `firestore.rules`

## Getting started

### Prerequisites

- A current Node.js LTS release (Vite 8 and TypeScript 7 need a recent Node)
- [Bun](https://bun.sh) or npm (the repo ships a `bun.lock`)

### Install and run

```bash
git clone https://github.com/work569594-stack/cyber-punk-craxy-shit.git
cd cyber-punk-craxy-shit

bun install        # or: npm install

cp .env.example .env
# edit .env (see below), then:
bun run dev        # or: npm run dev
```

The app starts on **http://localhost:3000** (override with `PORT`).

### Environment variables

| Variable | Required | Purpose |
|---|---|---|
| `GEMINI_API_KEY` | No | Enables live AI replies from UNKNOWN PROCESS. Without it (or while it is still `MY_GEMINI_API_KEY`) the entity answers with deterministic, clearance-aware lines. |
| `APP_URL` | No | Public URL where the app is hosted, used for self-referential links. |
| `PORT` | No | Server port, defaults to `3000`. |
| `DISABLE_HMR` | No | Set to `true` to turn off hot reload and file watching. |

### Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the Express and Vite dev server |
| `npm run build` | Production build into `dist/` |
| `npm start` | Run the server (set `NODE_ENV=production` to serve `dist/`) |
| `npm run preview` | Preview the Vite build |
| `npm run lint` | Type check with `tsc --noEmit` |
| `npm run clean` | Remove `dist/` and `server.js` |

### Production

```bash
npm run build
NODE_ENV=production npm start
```

In production the server serves the built `dist/` folder and falls back to `index.html` for client-side routes.

## API

| Route | Method | Description |
|---|---|---|
| `/api/health` | GET | Returns `{ ok, service, aiConfigured }` |
| `/api/entity/respond` | POST | Sends a prompt plus bounded game context to UNKNOWN PROCESS. Returns `mode: "deterministic"` without a key. |
| `/api/live-signals` | GET | Aggregates USGS, Spaceflight News and Open-Meteo data |

Request bodies are limited to 64 KB, and every array in the game context is length-capped before use.

## Project structure

```
.
├── server.ts                 Express server, API routes, Vite middleware
├── index.html                App entry
├── firestore.rules           Firestore security rules
├── security_spec.md          Data invariants and attack cases the rules cover
├── firebase-applet-config.json   Firebase web config
├── firebase-blueprint.json   Firestore data model
├── public/                   Static assets
└── src/
    ├── main.tsx, App.tsx     Entry and OS shell / navigation
    ├── components/           One file per view and overlay
    ├── engine/worldStore.ts  Game state and progression (Zustand)
    ├── data/                 Narrative, files, network graph, universe data
    ├── lib/                  Firebase setup and persistence (IndexedDB + Firestore)
    ├── audio/soundEngine.ts  Procedural soundscapes
    └── types/universe.ts     Shared types (views, regions, endings)
```

## Data and security

- **Local first:** the full session lives in IndexedDB (`root_access_07_db`).
- **Cloud sync:** after Google sign-in, sessions are stored at `/sessions/{userId}` with an optional `/dossiers` subcollection.
- **Rules** (`firestore.rules`, explained in `security_spec.md`):
  - Everything is denied by default, and the `/admins` collection is read-only for clients.
  - Only the owner (or an admin) can read or write a session.
  - `ownerId` and `createdAt` are immutable, and timestamps must equal `request.time`.
  - Document IDs must match `^[a-zA-Z0-9_-]+$` and stay at or under 128 characters.
  - Arrays and strings have hard size limits.
  - `universe_overrides` are admin-write only, and the public can only list `published == true`.
- Firebase web config values are not secrets. Access is enforced by the rules above. Keep `GEMINI_API_KEY` in `.env`, which is git-ignored.

## Using your own Firebase project

The repo points at the original project. To use your own:

1. Create a Firebase project, enable **Google** sign-in and create a Firestore database.
2. Replace the values in `firebase-applet-config.json` (including `firestoreDatabaseId`).
3. Deploy `firestore.rules` to your database.
4. Replace the hardcoded admin email in the `isAdmin()` function of `firestore.rules` with your own, or add an `/admins/{your-uid}` document from the Firebase console. Clients cannot create admin documents, because the rules block it.
5. Admins also need a verified email address.

## Contributing

Issues and pull requests are welcome. Run `npm run lint` before opening a PR.

## License

No license file is included yet. Add one (for example MIT) before accepting outside contributions.
