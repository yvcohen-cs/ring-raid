# Ring Raid

A real-time room-code strategy game for 2–8 players. This is the first playable pass: gathering, raids, building, the Dispatch Hall, live map movement, scoring, and both win conditions work. The art and balance are ready for further polish.

## Project context

Created by Yuval Cohen through a Handshake project activity with AI-assisted development in ChatGPT. The project was iterated through user playtesting, including a Dispatch Hall purchase fix and shorter raid timing.

[Play the hosted game](https://ring-raid-party-2026.grassisspiky.chatgpt.site)

This repository contains the recovered local Node.js build. The hosted Sites version is a separate deployment. Its browser client polls for match state every 500 ms, while the local client subscribes to Server-Sent Events.

## Run

1. Install Node.js 20 or newer.
2. Clone this repository or download and extract it from GitHub. Open a terminal in the repository folder and run `npm start`.
3. Open **http://localhost:3000** on the computer running the server.
4. To join from another device on the same Wi-Fi, open `http://YOUR-COMPUTER-LAN-IP:3000`. Replace `YOUR-COMPUTER-LAN-IP` with the computer's local network address. Every player chooses a name; the host shares the room code shown in the game.

There are no npm dependencies or accounts. The server listens on all local network interfaces. Allow local connections through your computer's firewall if prompted. `localhost` on a phone refers to the phone, so use the computer's LAN address there.

For quick timer testing, set `MATCH_SECONDS=30` before starting the server (for example, `MATCH_SECONDS=30 npm start` on macOS/Linux). Default matches last 600 seconds. Set `PORT` before launch to override port `3000`.

## Rules in this build

- Each player starts with 8 wood and 7 stone. A gathering trip brings back 3 wood, 3 stone, or 1 crystal. Only one crew can be away initially.
- After the host starts, everyone sees a synchronized five-second countdown. The match timer begins when the countdown finishes.
- Gathering takes 5 seconds before Workshop bonuses, to a minimum of 2 seconds. Raids take 8 seconds before Workshop bonuses, to a minimum of 5 seconds. Each Workshop level cuts 1 second from either trip.
- A raid always departs, even if the target has none of the chosen resource. It takes up to 3 on arrival, which may be zero. A target can only be raided by the same attacker once per 20 seconds. Vault levels lower the raid limit to 2, then 1.
- Grove and Quarry produce their level in wood and stone every 20 seconds. Workshop levels shorten trips by a second each.
- Levels 1, 2, and 3 cost 4 wood + 3 stone; 6 wood + 5 stone + 1 crystal; and 8 wood + 7 stone + 3 crystals, respectively. Core levels score 2/5/9; other levels score 1/3/6.
- Dispatch Hall costs 10 wood, 9 stone, and 5 crystals, scores 4 points, and unlocks a second simultaneous crew.
- A player wins immediately upon reaching all five level-3 buildings and the Dispatch Hall (37 points). Otherwise highest points after 10 minutes wins, then most crystals, then most unspent resources; any remaining tie is shared.

The map shows an unlabeled snowy mountain with wood at the foothills, stone on its lower and middle slopes, and shining crystals at the summit. Raids circle around it while gathering carts head toward resource sites. The end panel unfolds gently over two seconds.

Match data is held in memory and resets when the server restarts. Rooms expire after six hours. This build is intended for trusted local playtesting and has no public hosting or player accounts.

## How a match works

The host creates a room and shares its five-character code. Players can join while the room is in the lobby, and each name must be unique within that room. The host starts the countdown once at least two players have joined. Refreshing the same tab can restore a session while its room still exists.

Gathering gives predictable returns. Raiding ties up a crew for longer and pays out according to the target’s stock and Vault level when the raid arrives. A Grove and Quarry trade an upfront investment for passive income, a Workshop frees crews sooner, and a Dispatch Hall lets you keep two trips in flight. The Core is worth the most points of any single leveled building.

The game updates the map and standings as builds and trips resolve. The timer uses match state from the server, and the map animates crews between updates. Tapping a base shows its current state.

## Repository layout

| File | Role |
| --- | --- |
| [`server.js`](server.js) | Built-in Node HTTP server, room lifecycle, action validation, game rules, and live room snapshots. |
| [`public/app.js`](public/app.js) | Room session, requests, live updates, standings, controls, and Canvas rendering. |
| [`public/index.html`](public/index.html) and [`public/style.css`](public/style.css) | Lobby, match and results views, plus responsive layout. |
| [`package.json`](package.json) | Start command for the dependency-free Node build. |

The server advances active rooms every 500 ms. The client creates or joins through `POST /api/room`, reads an initial snapshot from `GET /api/state`, subscribes to `GET /api/events`, and sends builds and dispatches through `POST /api/action`. The server decides whether actions are allowed and calculates scores and winners.

## Local playtest

Use two independent browser sessions, such as a regular window and a private window. Create a room in one, join from the other, and verify that only the host can start it. After the countdown, build a Workshop, send a gathering crew, and check that both sessions see the resource return and standings update. For longer playtests, check that a raid can return empty, the Hall enables a second trip, and a fully upgraded citadel ends the match immediately. A short `MATCH_SECONDS` run is enough to exercise the timed result.

## Updating from the first build

Stop the previous server, replace the old `ring-raid` folder with this one, and restart it. This resets any active match. All players should refresh their page after the restart.
