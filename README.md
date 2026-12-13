# DB Revamped Launcher

**Owner and maintainer: Tongvow ([@Tongvow07](https://github.com/Tongvow07))**

## Who owns and runs DB Revamped

DB Revamped (https://dbrevamped.com) is owned, developed and run by Tongvow (GitHub `Tongvow07`, in game Tongvow).
That covers the whole project, not only this repository:

- **The launcher** (this repository): the Windows launcher, its installer, the Adobe AIR game app and the
  DB Revamped Game desktop app (Electron, launcher 1.7.0).
- **The DB Revamped game server**: its codebase lives in the private repository `Tongvow07/db-revamped-server`,
  which Tongvow owns and develops.
- **The web game engine**: the engine that runs the game in the browser at https://dbrevamped.com/web.
- **The live service**: Tongvow operates the live DB Revamped server, deploys every update and runs the website.

DB Revamped is a free, non-commercial revival of the game Dungeon Blitz. The ownership above is of the
DB Revamped project and its code. It is not affiliated with or endorsed by the creators or rights holders of
Dungeon Blitz, whose name, art, audio and characters belong to their respective owners.

## What the launcher does

- **Launcher window** (`DungeonBlitzR.hta`, `launcher-assets/ui.js`): a Windows HTML Application where players
  create an account or sign in, see when a newer launcher is out and start the game. It runs only the code
  installed with it.
- **AIR game app** (`air/`): `DBRevampedAir.as` downloads the game from dbrevamped.com and runs it in Adobe AIR's
  runtime, in a window or full screen. `build.js`, `build-mac.js` and `build-linux.js` build it for Windows,
  macOS and Linux. `flashplayer.exe` is the Flash Player projector, the older way to start the game.
- **Relay** (`air/src/dbrevamped/relay/`): lets the AIR app play on another Dungeon Blitz server and keeps a copy
  of a character's save on the player's PC for the launcher's transfer list. Nothing is sent from the relay; the
  player sends a transfer from the launcher and staff review it.
- **UI kit** (`dbui/`, `launcher-assets/dbui/`): exports the game's own window, button and font art for the
  launcher and checks it with `node dbui\build.js --verify`.
- **Installer** (`installer/`): the Inno Setup script `DBRevamped.iss` that builds "DB Revamped Setup", and
  `LauncherStart.cs`, a small starter that gives the launcher window its taskbar icon.

The DB Revamped Game desktop app (launcher 1.7.0) runs the web game engine in its own window. It is developed on
the owner's working branches and is not on this branch yet.

## Playing

Download and run "DB Revamped Setup" from https://dbrevamped.com, or extract this folder and double-click
`Play DB Revamped.bat`. Create an account, then press Launch Game. Windows only.
