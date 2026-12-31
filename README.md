# Tarkov Companion

A task planner for **Escape from Tarkov** (PvE, PvP and Seasonal). It reads the game's log files to see which tasks you have, then helps you do as many as possible in each raid. It runs on your own PC and opens in your browser. There's no account and nothing to sign in to.

- **Tasks:** what's active, what's next, and what each task unlocks
- **Raid:** maps with quest items, exits, keys and loot, plus your own route and packing list
- **Items:** what to keep or sell, live flea prices, and a scanner that reads a screenshot of your stash
- **Hideout, Ammo, History:** upgrades and craft profits, an armor and bullet drop calculator, and your past raids

## What you need

| | |
|---|---|
| **Windows 10 (1809 or newer) or 11, 64-bit** | Required |
| **Escape from Tarkov**, installed on the same PC | Required, since your tasks come from its logs |
| **[Tarkov-Companion-Setup.exe](Tarkov-Companion-Setup.exe)** | Required. This is the only file you need from this page |
| **[ffmpeg](https://ffmpeg.org/download.html)**, version 8 or newer | Optional. Only for "Record my tasks", which reads your kill and item counts off the screen |

You don't need to install Python; Setup includes it.

## Install

1. Download and run `Tarkov-Companion-Setup.exe`. Windows may say it's from an unknown publisher, because it isn't signed. Click **More info**, then **Run anyway**. https://github.com/TaylorJNelson/tarkov-companion/blob/main/Tarkov-Companion-Setup.exe <img width="1860" height="907" alt="image" src="https://github.com/user-attachments/assets/91b62260-34b2-47d7-96ec-ab09d19cc565" />
2. Setup asks for ffmpeg. If you want recording, follow the link it shows, download `ffmpeg-release-essentials.zip` (about 115 MB) and choose that file. You don't need to unzip it. Otherwise, continue without it.
3. Leave the game data download ticked (about 75 MB).
4. Start **Tarkov Companion** from the Start menu. It opens http://127.0.0.1:8420 in your browser. Keep the black window open while you use it.
5. Click the gear and set your level and trader levels, then set your hideout on the Hideout page. The game's logs don't have those.

If it can't find your logs, enter the game's `Logs` folder in Settings. The game deletes old logs, so you may have to mark tasks you finished long ago by hand.

## Where your data is stored

Everything stays on your PC, in the folder you installed to (normally `%LocalAppData%\Programs\Tarkov Companion`):

| In the `data` folder | What it is |
|---|---|
| `state.json` | Your progress, settings, keys and hideout |
| `events.json` | Task, raid and flea sale history read from your logs |
| `recordings` | Your last task recording, if you made one |
| `game.json`, `prices.json`, `maps`, `icons` | Downloaded game data |

PvP and Seasonal have their own files in `data\pvp` and `data\season`. Your routes and checklist ticks are kept in your browser. Screenshots you scan are read inside the page and never saved.

Only your own PC can open the planner's page. Installing a newer version keeps your progress, and uninstalling asks before deleting it.

## Where it gets its data

- **Your tasks, raids and flea sales** come from the game's log files, which it only reads. It never touches the game's memory, files, network traffic or input.
- **Quests, items, prices, maps and pictures** are downloaded from [tarkov.dev](https://tarkov.dev). Quest data refreshes when you start the planner, if it's over a day old. Prices refresh about every 10 minutes while you're using a page that shows them.
- **The list of tasks removed from the game** and the Cultist Circle recipes come from the [Escape from Tarkov Wiki](https://escapefromtarkov.fandom.com/).
- **MapGenie** is a website shown inside the planner, and loads only if you open it.
- **GitHub** is where updates come from. The planner checks for a new version when it starts and installs it by itself. While it's open, it only tells you.
