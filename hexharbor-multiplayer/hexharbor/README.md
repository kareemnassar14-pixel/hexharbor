# Hex Harbor — classic four-player island game

Hex Harbor is an original browser-based multiplayer implementation of the classic Catan base-game rules. It is not affiliated with CATAN®, Colonist.io, or their publishers.

## Implemented rules

- Four-player private rooms with room codes and shareable invite links.
- Randomized standard 19-hex island, 54 intersections, 72 road edges, standard resource and number-token distributions, desert robber, and nine ports.
- Number-token placement avoids adjacent red 6/8 tokens.
- Snake-order setup: each player places two settlements and two adjacent roads; the second settlement grants its adjacent starting resources.
- Server-authoritative dice rolls and resource payouts, including cities producing two cards and bank-shortage rules.
- Standard building costs and piece limits: roads, settlements, and city upgrades; settlement distance rule and road-network connectivity are enforced.
- Seven: players holding more than seven resource cards discard half (rounded down); the current player moves the robber and may steal one random card from an adjacent opponent.
- Player-to-player offers and accept/decline responses.
- Bank and port trades at 4:1, 3:1 generic ports, and 2:1 resource ports.
- Development-card deck with 14 Knights, 5 Victory Points, and 2 each of Road Building, Year of Plenty, and Monopoly. Cards bought this turn cannot be played this turn; one development card may be played and one purchased per turn. Victory Point cards remain hidden from opponents.
- Longest Road (5+) and Largest Army (3+) awards, including tie/holder rules and road interruption by opponent settlements.
- Ten-point win condition, including hidden Victory Point cards.

## Run locally

1. Install Node.js 18 or newer.
2. In this folder run `npm install`.
3. Run `npm start`.
4. Open `http://localhost:3000`.
5. Open the page in four browser sessions/devices, create a room, and join using the invite link or code. The host starts once all four seats are filled.

## Deploy publicly

This project includes a Render Blueprint (`render.yaml`).

1. Push this folder to a GitHub repository.
2. In Render, choose **New + → Blueprint** and connect that repository.
3. Deploy the `hex-harbor` web service. Render supplies the public URL.
4. Open the URL, create a room, and share the room link with your friends.

The server uses Socket.IO/WebSockets and must run on a Node.js host that supports persistent WebSocket connections.

## Current operational limitations

- The game requires exactly four players to start.
- Rooms and game state are stored in server memory. A server restart or sleeping free instance ends active games; use an always-on instance and persistent room storage for production.
- Players can resume their seat after a browser refresh or temporary disconnect using a private browser token, as long as the server process and in-memory room still exist.
- Some development-card choices (notably Knight target and Road Building edge selection) use prompts and edge/hex IDs rather than polished in-board selection dialogs.
- This project has been syntax-checked and its board topology/setup flow smoke-tested in a mocked Socket.IO session. Install dependencies and run the app in a real browser before public use; no external hosting deployment has been performed.

## Windows

Double-click `START-WINDOWS.bat` after installing Node.js. It installs dependencies and starts the local server.
