<p align="center">
  <a href="https://fluxcs.app"><img src="images/flux-cs2-tournament-panel.jpg" alt="Flux App - run CS2 tournaments from one panel, no plugin on your game server" width="100%"></a>
</p>

<h1 align="center">Flux - CS2 tournament panel, no server plugin needed</h1>

<p align="center">
  Run Counter-Strike 2 tournaments, leagues, scrims and PUGs from your browser:<br>
  map veto, ready-up, knife round, pauses, round restore, brackets, live stats and stream overlays.
</p>

<p align="center">
  <a href="https://fluxcs.app"><b>Website</b></a> ·
  <a href="https://fluxcs.app/watch">Watch it (88 s)</a> ·
  <a href="https://fluxcs.app/matches">Real matches</a> ·
  <a href="https://fluxcs.app/pricing">Plans</a> ·
  <a href="https://discord.fluxcs.app/">Discord</a> ·
  <a href="https://x.com/Fluxcsapp">X</a>
</p>

> **Looking for a CS2 tournament plugin, a match plugin or a PUG plugin?**
> Flux does that job without one. It controls a normal CS2 server over RCON and reads the server's own log, so there is no SourceMod, Metamod or CounterStrikeSharp to install, and no plugin to fix after a CS2 update.

This repository is the public home of Flux: what it does, how to use it and where to ask. **Flux is not open source, so there is no source code here.** To get access, [ask on Discord](https://discord.fluxcs.app/) or email [contact@fluxcs.app](mailto:contact@fluxcs.app).

## Contents

- [What it looks like](#what-it-looks-like)
- [What Flux does](#what-flux-does)
- [How it works](#how-it-works)
- [Get started](#get-started)
- [Commands players type in chat](#commands-players-type-in-chat)
- [Who it is for](#who-it-is-for)
- [Questions](#questions)
- [Get access](#get-access)

More detail: [Getting started](docs/getting-started.md) · [All features](docs/features.md) · [Chat commands](docs/commands.md) · [FAQ](docs/faq.md)

## What it looks like

**The admin's page.** Everything for one match: pauses, round restore, moving to another server, map controls.

![Flux admin page of a CS2 BO3 with match controls, pauses, round restore and server migration](images/cs2-match-admin-panel.jpg)

**The public match page.** Live score, kill feed, round history and full player stats for viewers.

![Public CS2 match page with player stats, ADR, KAST, HLTV 2.0 rating, round history and kill feed](images/cs2-match-stats-kill-feed.jpg)

**The season leaderboard.** Every player of the event, with filters by map, team and stage.

![CS2 season leaderboard with K/D, ADR, KAST and ratings for every player](images/cs2-season-leaderboard.jpg)

**From sign-in to a live match in one short video:**

[![Watch: setting up a CS2 match in Flux, from sign-in to live](images/watch-flux-setup-video.jpg)](https://fluxcs.app/watch)

## What Flux does

| | |
|---|---|
| **Map veto** | Each captain gets a link and bans or picks in the browser. Viewers can watch it live. BO1, BO3 and BO5. |
| **Match flow** | Ready-up, roster check, knife round with stay or swap, halftime, overtime, next map. |
| **When something breaks** | Technical and tactical pauses, one-click round restore, map replay, and moving a live match to another server with the same score. |
| **Brackets and seasons** | Single and double elimination, Swiss, round-robin and GSL groups with playoffs. Results move the bracket by themselves. |
| **Live stats** | Kill feed, round history, K/D, ADR, KAST, HLTV 2.0 rating and Flux 3.0 with round swing. |
| **Stream overlays** | Scorebar, radar, player cards and kill feed as one OBS browser source, with a live control desk and a theme designer. |
| **Teams and coaches** | Team pages, tactical timeouts from a coach's tablet, automatic coach muting on TeamSpeak. |
| **Around the event** | Discord posts, demo links, Google Sheets export, stream delay, private matches, 14 languages. |
| **For developers** | REST API with keys, a live event feed and signed webhooks. |

See [all features](docs/features.md).

## How it works

```mermaid
flowchart LR
  A[Admin in the browser] --> F((Flux))
  C[Captains: veto link] --> F
  F -- RCON commands --> S[Your CS2 server]
  S -- server log --> F
  F --> P[Public match pages, brackets, stats]
  F --> O[OBS overlays]
  F --> D[Discord, API, webhooks]
```

1. Flux sends commands to your server over **RCON**: load the config, change the map, pause, restore a round.
2. The server sends its **log** back: every kill, round and chat line, as it happens.
3. Flux turns that into the match page, the stats, the bracket and the stream overlay.

Your server stays a normal CS2 dedicated server. CS:GO servers work the same way.

## Get started

**You need** a CS2 dedicated server with RCON turned on. That is all.

1. **Get your login.** [Join the Discord](https://discord.fluxcs.app/) or [send us your requirements](https://fluxcs.app/pricing). There is nothing to install or host for the panel.
2. **Add your server** with its address, port and RCON password. Flux sets up the log address itself.
3. **Add the teams** and their players by Steam profile.
4. **Create the match** and pick the format. For an event, make a season first so the settings are filled in every time.
5. **Send the veto links** to the captains. When the last map is picked, the server is ready.
6. **Players join and type `!ready`.** Knife round, live, stats, next map: Flux takes it from there.

The full walk-through is in [Getting started](docs/getting-started.md).

## Commands players type in chat

| Command | What it does |
|---|---|
| `!ready` | Ready up in warmup |
| `!stay` / `!swap` | Choose the side after the knife round |
| `!tac` | Tactical timeout |
| `!tech` | Technical pause |
| `!unpause` | Resume, once both teams agree |

Admins have more, such as `!restore 12`. See [all commands](docs/commands.md).

## Who it is for

- **Tournament organisers** running online cups, qualifiers or LAN events
- **Leagues** with weekly matches, standings and season stats
- **Communities** hosting scrims, PUGs and 10-mans. A quick match needs no rosters: players join, the admin starts
- **Streamers and casters** who want overlays, stats and an analyst desk from the same place

You can also have us run the matches, arrange the game servers or work with you at the venue. See the [plans](https://fluxcs.app/pricing).

## Questions

<details>
<summary><b>Is Flux a CS2 plugin?</b></summary>
<br>
No. It does what people usually look for in a tournament or PUG plugin, but from outside the server. You add the server in the panel and that's it.
</details>

<details>
<summary><b>Is it an alternative to MatchZy, Get5 or eBot?</b></summary>
<br>
Yes. Veto, ready-up, knife, pauses and round restore are all there, together with public match pages, brackets, seasons and overlays. There are guides for <a href="https://fluxcs.app/guides/matchzy-get5-alternative">MatchZy and Get5</a> and for <a href="https://fluxcs.app/guides/ebot-alternative">eBot</a>.
</details>

<details>
<summary><b>Does it work at a LAN?</b></summary>
<br>
Yes. Venue servers run from the same panel, and you don't need to change anything on the venue network.
</details>

<details>
<summary><b>Where is the code?</b></summary>
<br>
Flux is a closed-source product. This repository only has information about it.
</details>

More in the [FAQ](docs/faq.md).

## Get access

Access is by request while Flux is in beta.

- **Discord:** [discord.fluxcs.app](https://discord.fluxcs.app/)
- **Email:** [contact@fluxcs.app](mailto:contact@fluxcs.app) - tell us your dates, format, number of teams, and whether it is online or LAN
- **Plans:** [fluxcs.app/pricing](https://fluxcs.app/pricing)

If Flux looks useful, a ⭐ helps other organisers find it.

---

<sub>Flux (also Flux CS2, FluxCS or FluxBot) is made by the Flux Team. Counter-Strike is a trademark of Valve Corporation. Flux is not affiliated with Valve or with any other product named here.</sub>
