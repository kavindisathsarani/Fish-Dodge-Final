# Fish Dodge: Count to Survive

CIS045-3 Distributed Service Architectures - Assignment 1.
**Name:** [Don Kavindi Sathsarani Manimendra] | **Student ID:** [2620892]
A 2D underwater game (10 progressively challenging levels) with fish food collectibles and a Fish Count mini-game powered by the Fish Game API.
Plain HTML + CSS + JavaScript (ES modules). No build step, no framework.

## 1. Run it
ES modules require an HTTP origin rather than `file://`:
- **VS Code:** install "Live Server", right-click `index.html` > *Open with Live Server*, or
- **Terminal:** `npm start` (runs `npx serve . -l 5173`), then open http://localhost:5173

## 2. Set up Supabase
> The submitted version is already connected to Supabase. Follow these steps only to use your own project.

### Create a project
1. Go to https://supabase.com, sign in and click **New project**.
2. Choose a name, set a database password and pick the nearest region, then wait for it to finish setting up.

### Create the database
Open **SQL Editor** in the Supabase dashboard. For each file below, paste its contents and click **Run**, in this order:
1. `supabase/schema.sql` (creates the 3 base tables: `profiles`, `player_progress`, `game_runs` + RLS).
2. `supabase/leaderboard.sql` (adds the `get_leaderboard()` function and permission to display usernames on the global board).
3. `supabase/delete_account.sql` (adds the `delete_my_account()` function for player account deletion).
4. `supabase/fix_new_players.sql` (auto-creates profile and progress rows for new signups, repairs existing players missing them, and updates `get_leaderboard()` so no player is hidden from the board).

### Turn off email confirmation
Go to **Authentication > Providers > Email** and turn **OFF "Confirm email"**. Players log in with a username, not a real email address.

### Connect the game to your project
1. Go to **Project Settings > API**.
2. Copy the **Project URL** and the **publishable (anon) key**.
3. Open `js/config.js` and paste them in:

   ```js
   export const SUPABASE_URL = "https://YOUR-PROJECT-ID.supabase.co";
   export const SUPABASE_ANON_KEY = "YOUR-PUBLISHABLE-KEY";
   ```

4. Save the file and reload the game. Registering a new account should now create a player in **Authentication > Users**.

> Only use the **publishable (anon)** key in `config.js`. Never put the `service_role` key in the project. It must stay private.

Usernames map to `username@fishdodge.app` internally for Supabase Auth.

## 3. Fish Game API
`js/api.js` connects to `https://marcconrad.com/uob/fish/api.php?out=json&base64=no`.
It receives an image URL and solution count. The raw response is printed in DevTools console (F12) as `[Fish API] raw response`.

## 4. Gameplay Rules & Features
- **10 Levels:** Each level is faster, with narrower gaps and denser rock walls. World speed rises 215 → 385 px/s, the fish's swim speed 330 → 465 px/s, the gap shrinks 118 → 64 px, columns grow from 7 → 25 and come closer together. Columns get thicker (2-3 rocks deep) in later levels, and from level 4 the gaps drift up and down. The generator guarantees every gap is reachable in time, so each level is always beatable.
- **Fish Food Collectibles:** Orange glowing pellets appear between obstacle walls (+50 points each). Collecting them triggers a particle burst effect.
- **Scoring System:**
  - Passing a rock column: +25 points
  - Collecting fish food: +50 points
  - Level completion: +250 points
  - Correct Fish Count mini-game answer: +50 points
- **Life System:** 3 lives per run. Rock collision triggers screen-shake, red flash, -1 life, and glides the fish back to the last cleared checkpoint (a short smooth rewind) with 1.6s invulnerability.
- **Fish Count Mini-Game:** At 0 lives, players solve a 60-second counting challenge from the Fish Game API. Correct answer restores all 3 lives and restarts the level from the beginning with a +50 bonus.
- **Global Leaderboard:** Ranks all registered players by highest achieved score, displaying ranks with medals, highlighting the current user, and showing total registered players.
- **Account & Security:** Password updates handled in a dedicated modal with show/hide password toggles and live validation. Account deletion requires explicit typing of "DELETE".
- **Viva Demo / Dev Mode:** Hold **Shift + D** on the Main Menu to toggle a developer level selector allowing direct jumps to any level (1–10).

## 5. Architecture & Four Core Criteria

| File | Primary Role | Assessment Criterion |
|---|---|---|
| `index.html` | Clean UI structure and screen sections | User Interface |
| `css/main.css`, `css/hud.css` | Underwater theme, glassmorphism, responsive layout | User Interface |
| `js/app.js` | Coordinates screen transitions, forms, and game events | Event-Driven Programming |
| `js/events.js` | Custom EventTarget event bus (`emit` / `on`) | Low Coupling / High Cohesion |
| `js/input.js` | Keyboard, on-screen buttons and press-and-drag steering (the fish follows your finger/mouse) | Event-Driven Programming |
| `js/art.js` | All artwork (fish, food, corals, kelp, rocks) drawn from code as SVG; used by the menus and baked into sprites for the game | High Cohesion |
| `js/rng.js` | Small seeded random generator so levels and art are deterministic | High Cohesion |
| `js/game.js` | Canvas game loop (sprite-based, hi-dpi, eased movement), collisions, particles | High Cohesion |
| `js/levels.js` | Deterministic level config, procedural obstacle & food generation | Low Coupling / High Cohesion |
| `js/scoring.js` | Centralized score rules and calculations | High Cohesion |
| `js/fish-count.js` | Mini-game logic, countdown timer, submission handling | Event-Driven Programming |
| `js/api.js` | External Fish Game API client | Interoperability |
| `js/supabase.js`, `js/config.js` | Supabase SDK initialization (loaded in the background with a time limit) and config | Interoperability |
| `js/auth.js` | Registration, login, password-checked session restore, password change, account deletion. The username cookie only pre-fills the login box; it never logs you in | Virtual Identity |
| `js/progress.js` | Progress synchronization, run histories, global leaderboard RPC | Virtual Identity |
| `js/ui.js` | HUD, menu statistics, leaderboard DOM rendering, live hints | High Cohesion |
| `js/validation.js` | Reusable username/password validation rules | High Cohesion |

### Key Viva Discussion Points:
1. **Low Coupling & High Cohesion:** `game.js` contains no DOM references or database calls; it interacts strictly with canvas and emits events through `events.js`. Data generation (`levels.js`) and score calculations (`scoring.js`) are pure modules.
2. **Event-Driven Programming:** Custom event bus decouples systems (e.g. `food-collected`, `life-lost`, `out-of-lives`, `level-complete`). UI and audio hooks react asynchronously without direct function coupling.
3. **Interoperability:** Integration with the external REST Fish Game API via asynchronous HTTP fetch with JSON parsing, alongside Supabase BaaS (PostgREST API and RPC calls).
4. **Virtual Identity:** User accounts, encrypted authentication, Row Level Security (RLS) policies ensuring players only modify their own records, and RPC-based public leaderboards without exposing privileged database keys.

## 6. Project Links
- **Demo video (Google Drive):** [Watch the demo video](https://drive.google.com/file/d/1wzaIw0OCikbgBBsQ7JvhYPjw8pXrGaDQ/view?usp=sharing)
- **Live deployment (Vercel):** [Play Fish Dodge]()

## 7. References and Acknowledgements
- Fish Game API by Marc Conrad: https://marcconrad.com/uob/fish/doc.php
- Supabase (authentication and database): https://supabase.com/docs