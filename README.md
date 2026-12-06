# MVO Hump-Day Challenge

A casual multiplayer game: the game master speaks a language on the team call, and players drop a pin on the world map where they think it's spoken. Closest pins win.

## How to play
1. Open the game page and click **Host a new game**. You become the game master.
2. Pick the challenge area and the language, check the correct countries, then click **Save answer and open the lobby**.
3. Copy the **player link** and share it. Players type a nickname to join.
4. Click **Start round** and speak the language. Hints unlock over time, then everyone's pins show, then the answer.

Bookmark your game master link so you can come back to your game.

## How it works
A single static page (GitHub Pages). Players sync through a free public MQTT broker (HiveMQ, with EMQX as a backup). The answer stays in the game master's browser until it is revealed. Map data: Natural Earth (public domain). Libraries: d3, topojson-client, mqtt.js.
