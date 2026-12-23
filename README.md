# MVO Hump-Day Challenge

A casual multiplayer game: the game master speaks a language on the team call, and players drop a pin on the world map where they think it's spoken. Closest pins win.

## How to play
1. Open the game page and click **Host a new game**. You become the game master.
2. Pick the challenge area and the language, check the correct countries, then click **Save answer and open the lobby**.
3. Copy the **player link** and share it. Players type a nickname to join. Nicknames are cleared for every new game.
4. Click **Start round** and speak the language. Hints unlock over time, then everyone's pins show, then the answer.

The browser that created the game is the game master. Opening the same page anywhere else does not give control. To host from another device, use **Copy my private host link** and never share it.

## How it works
A single static page (GitHub Pages). Players sync through a free public MQTT broker (HiveMQ, with EMQX as a backup).

- The player link holds a room code, which is a fingerprint of the game master's public key. Every game update is signed with the matching private key, so players ignore updates from anyone else.
- Messages are encrypted with a key taken from the link, and expire on the broker (12 hours for players, 7 days for the game).
- The answer is only readable by the game master until it is revealed.
- Leaderboard: points by distance to the closest correct country, then the closer pin, then the faster pin.

Map data: Natural Earth (public domain). Libraries: d3, topojson-client, mqtt.js, TweetNaCl.
