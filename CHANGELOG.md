# Changelog

> [SurvivalServers.com](https://www.survivalservers.com/services/game_servers/windrose/?utm_source=github&utm_medium=changelog&utm_campaign=windrose_plus) runs Windrose servers with Windrose+ installed.

## [1.3.31] - 2026-12-01

### Changed

- **Plainer words in the dashboard, the Sea Chart, the console answers and the installer.** Tabs and headings are in sentence case, the server shows as Online or Offline, the login box has a label and a Log in button, and every error says what happened and what to do next. If a script of yours reads a console answer, check it against the new [command list](docs/commands.md). The `wp.tp` answer is unchanged.
- **The Sea Chart's Layers panel closes with an X,** like the Items and Search panels.

### Fixed

- **Building the Sea Chart map or the item catalog never deletes files outside its own temporary folder.** If that folder holds a link to another folder, only the link is removed.

## [1.3.30] - 2026-11-15

### Security

- **Debug commands hide more kinds of addresses and IDs.** With `debug.show_player_ids` off, `wp.probe_player`, `wp.peek`, `wp.gm`, `wp.props`, `wp.discover` and `wp.settings` now also hide GUIDs, IPv6 addresses in every written form (link-local addresses with a zone, IPv4 addresses written as IPv6, addresses in brackets), the port after an address, and Steam IDs that start 7656120. Version numbers, times and ordinary text are left alone.

### Fixed

- **The console no longer switches off while `windrose_plus.json` is being saved.** The mod reads the file before every console command. A read in the middle of a save used the defaults for that command, and a file missing for a moment was replaced with a new default one. It now keeps the last good settings and says so in the console log and in the `wp.reload` answer ("windrose_plus.json could not be read: keeping the last good settings until it can"). A complete new file takes over at once, so a new RCON password replaces the old one on the next command. A file saved with a byte order mark now loads.
- **A setting for a row this game version does not have no longer stops every second start.** A typo, or a row a game update renamed, made `StartWindrosePlusServer.bat` refuse to start the server every other time. The setting is now skipped with a warning.
- **A game update that changes only the game's `.utoc` and `.ucas` files rebuilds your settings.** Only the `.pak` file was checked before, so such an update kept settings built from the previous game version.
- **On Windows PowerShell 5.1, a warning from repak or retoc no longer stops the settings build or the item catalog.**
- **Very large settings, such as `MaxWeight = 99999999`, no longer fail the build's check.**
- **Multipliers in `windrose_plus.json` that are not numbers are refused with a clear message**, and an unknown name such as `"harvest"` is named and ignored instead of stopping the build. NaN and Infinity in `windrose_plus.harvest.ini` are skipped.

### Added

- **`THIRD-PARTY-NOTICES.md` and the licence of every bundled part** (Leaflet, UE4SS, repak, retoc and the libraries inside `windrose-heal`).

## [1.3.29] - 2026-11-10

### Security

- **`wp.peek` and `wp.probe_player` no longer run from the web dashboard.** Both can read players' account IDs, and the dashboard can be reached from other computers. The dashboard now refuses them (HTTP 403) before they reach the game. A tool on the server itself can still run them through the command files in `windrose_plus_data\rcon`.
- **Wrong passwords from many addresses at once no longer lift the dashboard's login blocks.** The list of addresses with wrong tries emptied itself at 5,000 addresses, which lifted every block. It now makes room by forgetting addresses that are not blocked, quietest first, and keeps every block.

### Changed

- **Debug commands no longer show players' network addresses or account IDs.** `wp.probe_player`, `wp.peek` and `wp.gm` leave them out of their answers unless the new `debug.show_player_ids` setting is `true`. It is off by default.

### Fixed

- **The harvest example file lists resources you can gather.** `windrose_plus.harvest.default.ini` had a `Charcoal` key that never matched anything: the game's files call that item `Coal`, so the key is now `Coal`. `Hardwood` and `Salt` are new. `Ash`, `Feather`, `Leather`, `GoatHorn` and `Bezoar` are gone, because nothing you gather drops them. If your own `windrose_plus.harvest.ini` sets `Charcoal`, rename it to `Coal`.

## [1.3.28] - 2026-11-04

### Added

- **Add-ons can listen for events, answer commands later and run other commands** (#128 to #132, by Lycano). `API.on`, `API.once` and `API.emit` are an event bus; `player.join` and `player.leave` are on it. `API.registerEventSource` lets a native mod's Lua side feed it; polling starts only when a source is registered, so a server without one does no extra work (`events.poll_ms` sets the rate). A command handler can return `{ deferred = token }` and answer within 10 seconds with `API.completeDeferred`. `API.onConfigReload` runs after `windrose_plus.json` changes and still parses, so a half-saved file never hands an add-on the defaults. `API.listCommands` and `API.executeCommand` list and run commands; they do no access check, so the add-on decides who may run what. Commands can have subcommands, each with its own line in `wp.help <command>`. The [scripting guide](docs/scripting-guide.md) has examples.

### Fixed

- **The Sea Chart's terrain survives a restart.** An export taken in the lobby, before the world loads, replaced the terrain file with an empty one, and every map rebuild failed with "No components with heightfield data" until a player joined. The last good terrain file is now kept before each export and put back when an export has no land, and an export left waiting from before a restart no longer runs in the lobby (#138).
- **Click-to-teleport finds land after the first player joins.** The dashboard read the terrain heights once and kept them until it restarted, so a server that started before anyone was online sent teleports to the sea floor until the dashboard restarted (#139).
- **The Items panel shows readable stat names.** Some stats were listed under the game's code names, such as `ShipFireRangeRANK` or `Greatsword_Souldrinker_AbilityCooldown`. The catalog builder now writes a `label` for every stat and every number in an item's text, and the page uses it (#137).
- **Creatures with a one-word class name are named on the Sea Chart.** `BP_Skeleton_C` showed as part of an object path; it now shows as Skeleton (#137).
- **Folder names with `[` or `]` work.** The installer stopped at its first line in a folder such as `Windrose [EU]`, and the PAK builder had the same problem. `start_dashboard.bat` now finds the game folder from where it sits, so a `%` sign or a non-English letter in the path cannot break it. A failed copy of `UE4SS-settings.ini` now says so (#139).
- **A game folder at the root of a drive works with the map and catalog builders.** `D:\` reached them as `"D:\"`, which hid the closing quote (#139).

### Changed

- **Less work on an empty server.** With nobody online, the Sea Chart writer reads the player list every 10 seconds instead of every 2, so it walks the game's object list 16 times a minute instead of 64. A player joining an idle server appears within 10 seconds (#139).
- **The dashboard runs the map and catalog builders that ship beside it.** It used to look in the game folder's `windrose_plus\tools` first. That is the same folder for an `install.ps1` install, but where a host keeps the dashboard outside the game folder, a file placed in the game folder ran instead of the shipped tool (#135).
- **windrose-heal uses version 9 of the zip library.** This clears two advisories against the old version (GHSA-m665-v7pm-7grj, GHSA-8hxf-qr8p-62x4). Neither affected windrose-heal, but the old version no longer gets fixes (#139).
- **More tests run on every change:** every data file the mod writes and every dashboard route are checked against a written contract, the dashboard and maps are opened at five screen widths, and the installer is tested on a first install and a reinstall (#136, #139).
- **The README is shorter.** The status file, activity log and PAK safety notes moved to `docs/`, and repak, retoc and Leaflet are credited.

## [1.3.27] - 2026-11-01

### Removed

- `WindroseNativeProbe.dll`, a research tool no server loads, is no longer in the zip because one antivirus engine flagged it. It is still on the release page as its own download, and nothing else changes in this release.

## [1.3.26] - 2026-10-29

### Removed

- `tools/inject-ue4ss.ps1`, an unused helper script that antivirus tools flagged. Nothing in Windrose+ used it, and nothing else changes in this release.

## [1.3.25] - 2026-10-21

**After updating, everyone has to log in to the dashboard once more.** Sessions from earlier versions are no longer accepted.

### Security

- **The login cookie no longer carries part of a password hash.** Up to v1.3.24 the dashboard cookie began with the first 4 bytes of an unsalted SHA-256 of the RCON password, so one copied cookie (the dashboard runs on plain HTTP) let someone test password guesses offline. The cookie is now a random id and a time, signed with a key made from the server's own secret file and the current password. Changing the RCON password still logs everyone out. The signature check no longer stops at the first different character. A new `/logout` route clears the cookie.
- **Two dashboards on one address no longer log each other out.** Browsers send a host's cookies to every port on it, so logging in to one server's dashboard replaced the cookie of another server on the same machine. The cookie is now named after the dashboard's port (`wp_session_8780`). A cookie sent as `wp_session` is still read, for scripts that copy it.
- **Nobody can stall the dashboard without logging in.** The dashboard answers one request at a time, and the login page and the console route read a request body of any size, at any speed, before checking the password, so one slow or huge request held every other client. Login bodies are now limited to 8 KB and console commands to 64 KB, each must arrive within 10 seconds, and a request that is too large is refused before its body is read (HTTP 413). A character-repair upload that stops sending for 30 seconds is dropped.
- **Another web page can no longer post console commands with your login cookie.** A page served from another port of the same address counts as the same site for cookies, and the console accepted a command in any body format. A `POST` logged in by the cookie alone must now be sent as `application/json` (or `application/zip` for character repair), which browsers only send across sites after a check this dashboard does not pass. The dashboard page already sends both, and scripts that use the `X-RCON-Password` header are not affected.
- **The console's file channel accepts only command files.** Each line of `rcon\pending_commands.txt` was used as a file path and the file was deleted afterwards, so a line like `..\..\<file>` deleted that file. Only plain `cmd_<id>.json` names are read now. Reaching that folder needs write access to the server's files, so this mattered where several servers share one Windows login.
- **Commands run only while RCON is on.** The mod ran a command whenever its password matched the config, even with `rcon.enabled` off, or with a blank or `changeme` password that a half-written or recreated config falls back to. It now refuses them, and the dashboard answers "RCON is switched off" at once instead of after 25 seconds.
- `server/routes.json` is at `routes_version` 2 (the `/logout` route, the cookie name and the request limits).

### Fixed

- **Decimal settings are read correctly on every Windows language.** The INI reader used the machine's number format, so on German or Brazilian Windows `0.35` became 35 and `2.5` became 25, and on French, Russian or Polish Windows those values were dropped with a parser error. A dot is now always the decimal mark. A comma works as the decimal mark when the value has no dot (`0,35`). A value like `1,000` is refused with a message, because it could mean 1 or 1000. `tools/PAK_BUILDER_VERSION` is 2, because the same settings now build a different PAK on those machines. The Sea Chart's click-to-teleport height lookup had the same number problem and is fixed too.

- **`livemap.enabled` and `poiscan.enabled` set to `false` now switch those writers off.** The check read `false` as on, so the low-power advice in the config reference could not work.
- **`wp.tp` without a player name no longer moves everyone.** `wp.tp 100000 200000 5000` with two or more players online moved all of them. Without a name it now moves the only player online, and with several online it asks for a name. `wp.tp all <x> <y> [z]` moves everyone on purpose. The dashboard always sends a name, so it is not affected.
- **Lua mods load the way the docs say.** The loader only loads the folders named in `Mods/mods_registry.json`, and nothing wrote that file or mentioned it, so a mod dropped into `Mods/` never loaded. The README and scripting guide now explain the list. `install.ps1` writes it from the mod folders it finds (the bundled example stays off) and names any folder missing from it. Edits to a loaded mod are now noticed whatever they change; before, only the length and the first and last byte were compared, and a main file other than `init.lua` or `main.lua` was not watched.

- **Opening the Sea Chart no longer downloads the whole map.** Every open queued all 5,461 tiles of every zoom level, through a dashboard that answers one request at a time, so the console and status waited behind them (measured on a test tile set: 3,588 tile requests in the first 25 seconds before, 16 now). Only the tiles in view are fetched. Tiles and the dashboard's files now carry an ETag, and a browser that already has a file gets a short "not modified" answer instead of the file again. Tile sets built by this version have a `tileset_id` in `map_coords.json`; the chart adds it to tile addresses so the browser can keep tiles for a day and never shows tiles from an older build.
- **Rebuilding the map no longer blanks it or freezes the dashboard.** The tile builder deleted the old tiles before drawing new ones, so the chart was empty while it ran and stayed broken if it failed. It now builds into a separate folder and swaps it in when done, and keeps the old tiles if the swap cannot happen. The dashboard runs the build as its own low-priority process instead of inside its request loop, so it keeps answering meanwhile. The ocean tile is drawn once and copied.
- **The scanner's debug dots are off by default.** The POI scanner's audio-volume and overlap-volume markers covered the Sea Chart in blue and green dots. They start switched off now (Layers, "Scanner / debug"); places, quest and scenario markers still start on. A viewer who already changed layer settings keeps them.
- **The public map's status no longer shows file paths.** While the map is not built, `/api/public/mapinfo` returned the tile builder's script path and output to anyone; it now gives only the build state.

- **Player names and text in other languages show correctly.** On Windows PowerShell 5.1 the dashboard read its data files in the Windows code page, while the mod writes UTF-8, so "Jörg" came back as "JÃ¶rg" in `/api/status`, the map and console answers, and a password with a non-English letter could not log in. Every file is now read as UTF-8.
- **The console's audit feed shows the commands that were run.** It read a file that nothing ever wrote, so it was always empty. `/api/rcon/log` now returns the newest 50 console commands from the activity log (`logs\YYYY-MM-DD.log`), with time, sender, command and result, in the list the dashboard expects.
- **Status, map and console answers no longer fail while the mod rewrites a file.** A request that arrived while the mod was replacing a data file got an empty error; it now gets "being written, retry in a moment", and a console answer read half-written is read again.
- **A server folder with `[` or `]` in its path starts.** The dashboard looked up its folder with a wildcard path lookup.
- **A console command that times out does not run later.** The dashboard gives up after 25 seconds, but the mod still ran commands up to 30 seconds old, so a retry could run a command twice. The dashboard now withdraws a command the mod has not picked up when it gives up, and says so. Uncollected answers are cleaned up after 5 minutes.
- **A broken command file no longer loops.** A command whose `command` is not text, or whose `args` is not a list, gets an error answer; one that keeps failing before it can answer is dropped after three tries instead of being retried every second forever.
- **One bad number no longer stops a status file.** A NaN or infinite value (a coordinate read mid-update) made the JSON writer throw, and `server_status.json` stopped updating with no log line. Such values are written as `null`, and a writer that fails now logs the error once a minute.
- **`wp.status`, `wp.config` and `wp.multipliers` show all the multipliers that work**, including cooking speed and harvest yield.
- **`server.stop_with_game` works while someone has the map open.** The dashboard only checked for its game after a full second with no request, so a Sea Chart polling every few seconds kept a stopped server's dashboard running. It now checks between requests too (at most once a minute).
- **The public map's share token must match exactly.** It was compared without regard to upper and lower case.
- **`wp.kick` and `wp.ban` handle player names with spaces.** They used only the first word ("Some" for "Some Player"). The name is now the longest run of words that matches an online player, or a quoted name. `wp.unban` takes the whole name.

### Changed

- **The release zip is about 8 MB smaller.** It no longer carries the logo files, the README screenshots, a research note, the windrose-heal and C++ mod source code, or the unbuilt MapMaterializerExporter mod; the installer used to copy all of that into the game folder. They stay in the repository. The tools, DLLs, docs and everything a server runs are unchanged.
- **Docs match the code.** The README gives the real command count (32, plus 12 debug commands), a line for when PowerShell blocks `install.ps1`, what Administrator rights are actually needed for, what a reinstall overwrites, and how to stay on one version from a hosting panel or Docker image. `docs/commands.md` lists the missing HTTP routes and shows what `wp.perf`, `wp.memory`, `wp.jump`, `wp.gravity` and `wp.time` really print; `docs/config-reference.md` documents `debug.log_level` and when an RCON change takes effect. The storage hook research note moved to `docs/research/`.
- **`/repair` is gone from the route list.** Its page was removed earlier and the address only answered "not found".
- **The dashboard page no longer loads the map library twice.** About 260 lines of the old built-in map, unreachable since the Sea Chart moved into its own page, and the Leaflet library they needed (160 KB) are gone. The page looks the same.
- **Each release has a `SHA256SUMS.txt`** with the SHA-256 of `WindrosePlus.zip` and the three DLLs, so a download can be checked.

## [1.3.24] - 2026-10-20

### Fixed

- **`wp.kick`, `wp.ban` and `wp.unban` say when they cannot work.** These commands are carried out by the `WindrosePlusNative` C++ mod, which the installer has not enabled since v1.3.15. Without it they still answered `Kick requested for Alice` and left a request that nothing ever read, so the player stayed on the server. They now answer `Kick and ban are not available on this server, so Alice was not kicked.` (or `banned` / `unbanned`) and queue nothing. Windrose+ counts the native mod as present by the rule UE4SS uses to load it: `ue4ss\Mods\WindrosePlusNative\dlls\main.dll` exists and either `enabled.txt` is in that folder or `mods.txt` has `WindrosePlusNative : 1`. With the mod present, nothing changes. A request left behind by an earlier version is deleted, so it cannot run on its own later if the mod is switched on.

## [1.3.23] - 2026-10-18

Fresh screenshots of the current dashboard and Sea Chart in the README and `docs/screenshots`. No change to the mod.

## [1.3.22] - 2026-10-18

### Added

- **`server/routes.json`: every route the dashboard answers, with a version number.** Each route has its method, its login rule and a one-line description. `routes_version` (1 in this release) goes up whenever a route is added or removed or a request or response format changes, so a tool or port built against the dashboard's routes can tell after an update whether it needs to change. CI checks the list against the server code and fails when the routes changed and the number did not (#124).
- **`tools/PAK_BUILDER_VERSION`: goes up whenever the generated PAK output changes.** That covers new or renamed config keys, different files or fields patched, changed scaling or rounding, and a new repak or retoc. CI fails when the files that decide the output change without the version being raised or the change being marked as output-neutral (#124).
- **`/api/health` reports both numbers** as `routes_version` and `pak_builder_version`.
- **`server.stop_with_game`: the dashboard can stop itself when its game is gone.** For hosts and control panels that start the dashboard with the game: once the game has not been running from the server folder for 10 minutes, the dashboard exits instead of staying up on its port after a crash. Off by default; `WINDROSEPLUS_STOP_WITH_GAME=1` does the same.

### Changed

- **The Sea Chart's item catalog is built on your server from your own copy of the game.** When the dashboard starts it reads the game's item, recipe, crafting-station, trader and loot data and its English text out of the server's data files and writes the Items panel's catalog to `windrose_plus_data\catalog\v1` (about a minute at low priority, and only when the game files changed). The catalog now matches the game version you run: on Windrose 0.10.0.9.32 that is 1,161 items instead of the 840 in the old bundled snapshot, with stats and effect numbers from the game's own tables, recipes with their crafting stations, trader buy and sell offers, building costs, research unlocks, and where each item drops. No item data ships in the release zip anymore. Turn the build off with `"catalog": { "build": false }` in `windrose_plus.json`; the log is `windrose_plus_data\catalog\build.log`.
- **Catalog item ids are the game's own asset names** (for example `DA_EID_Cannon_12_ColdBarrels_Advanced`) instead of the old lowercase ids.

### Fixed

- **Settings on the first row of a curve table now apply.** Since v1.1.21 the curve-table reader started every table at its second row: it took the end of the first row for the start of the table. So any `windrose_plus.ini`, weapons, food, gear or entities value aimed at a table's first row was built into nothing, without a warning, and a one-row table could not be read at all. None of the settings listed in the default INI files sits on a first row, so only hand-added keys were affected (for example `[PlayerStats] Health`, which is `Hero_Health`, or the Stone axe's attack power); those now apply. The reader now follows the table's own header and reads exactly the number of rows the table lists, and the PAK builder warns if it ever reads fewer. The item catalog also gains two ship reload values it was missing.
- **Servers no longer crash a few seconds after starting about 1 time in 4.** UE4SS ships sample mods switched on: console and cheat-manager enablers, keybinds, the Blueprint mod loader and two more. On a Windrose dedicated server they do nothing, and with them on the game crashed 3 to 12 seconds after launch (a heap error) in 20 of 66 test starts, with or without Windrose+. With them off it crashed in 0 of 48 starts, 12 of them with Windrose+ running. Windrose+ does not use them, so the installer now switches them off in `ue4ss\Mods\mods.txt` and says which. To use one, set its line back to 1.
- **The Sea Chart is the same way round as the in-game map.** The game's own minimap draws world -Y at the top and +X to the right (its N, E and S marks), and walking north lowers Y and leaves X alone (#121). Since v1.3.16 the chart put world +X at the top, a quarter turn off. It now draws world X to the right and world Y down, so north is at the top, and players, mobs, markers, overlays and click-to-teleport move with the terrain as before. Tiles built by v1.3.16 to v1.3.21 are turned back as the chart draws them, so the chart is right straight after the update; `wp.mapgen` rebuilds them in the new layout (`"orientation": "game"` in `map_coords.json`) whenever convenient. Tiles from before v1.3.16 were already this way round.
- **The installer installs the UE4SS build Windrose+ is tested with.** It used to fetch whatever UE4SS's `experimental-latest` tag pointed at that day, and that tag is rebuilt every few days (most recently on 2026-10-14), so two self-hosted servers installed a week apart could run different, untested loaders. It now downloads `UE4SS_v3.0.1-944-g0196ef29.zip` and refuses it unless its SHA-256 matches. A server that already has a different UE4SS build gets the tested `dwmapi.dll` and `UE4SS.dll`, with its mods and settings kept; `install.ps1 -KeepCurrentUE4SS` leaves an existing UE4SS alone.
- **The dashboard's fonts now ship with their licences.** Cinzel, Cormorant Garamond and IBM Plex Mono are under the SIL Open Font License 1.1, which requires the licence to go with the fonts; each now has its OFL file in `server/web/vendor/fonts`.

### Removed

- **The resource-zone hints layer on the Sea Chart.** Its data did not come from the game files and went with the bundled catalog.
- **The optional layout-runtime provider overlay.** `server.layout_runtime_url` / `WINDROSEPLUS_LAYOUT_RUNTIME_URL`, the save-file scanner behind it (`server/lib/Get-LayoutFingerprint.ps1`), the `/api/layout`, `/api/layout/runtime`, `/api/public/layout` and `/api/public/layout/runtime` routes, the curated quest, POI, biome and junction layers they fed, and `livemap.overlay_transform` are gone. The Sea Chart's places come from Windrose+'s own POI scanner, which is now shown by default. Terrain, players, mobs, resource nodes, the item catalog and the optional `runtime_overlay.json` layers are unchanged; an item's "show on map" link now matches POI scanner markers only. Leftover `layout_scan.json` and `layout_runtime.json` files in `windrose_plus_data` are no longer read and can be deleted.

## [1.3.21] - 2026-10-13

### Changed

- **New item and map icons on the Sea Chart.** The Items panel, search and map markers use 39 new icons made for Windrose+: one per kind of item (food, armour, ring, recipe, ship weapon and so on) and one per map layer. They replace the copies of the game's own icon artwork bundled since v1.1.23. Item names, stats, recipes, vendor trades and drop sources are unchanged. The release zip is about 29 MB smaller.
- **The README's Items panel screenshot is gone for now.** It showed the old icons; a new one follows.

## [1.3.20] - 2026-10-13

### Changed

- **The screenshots in the release zip use neutral names.** The console and Sea Chart screenshots under `docs/screenshots` showed a server name and a player name from a test session. They now read "Windrose Server" and "Marlow", and the unused v1.0 Sea Chart screenshot is gone. The mod, dashboard and tools are unchanged from v1.3.19, so a server already on v1.3.19 does not need to update.

## [1.3.19] - 2026-10-12

### Fixed

- **The release zip no longer carries the repository's `scripts/` folder.** v1.3.18 shipped `scripts/verify-published-artifacts.py`, a CI helper for this repository. Hosts that unpack the zip straight into `ue4ss\Mods\WindrosePlus` then had a `scripts` folder next to the mod's `Scripts` folder, which is the same folder on Windows, so the mod's own scripts could not be moved into place and Windrose+ did not load. Everything else is identical to v1.3.18.

## [1.3.18] - 2026-10-12

### Security

- **The dashboard no longer lets requests from the server machine in without a password.** Up to v1.3.17 every request from the same machine skipped the login. Behind a reverse proxy on that machine (nginx, Caddy, IIS, AMP) that meant anyone who could reach the proxy had the full dashboard and RCON with no password, which is the likely reason setting a password never brought up a login there (#122). It also let any web page open in a browser on the server send RCON commands to it. Every request now needs the password: the dashboard login cookie, or an `X-RCON-Password` header for scripts. If a reverse proxy on the same machine does its own login and you want the old behaviour, set `"server": { "trust_loopback": true }` in `windrose_plus.json` (or `WINDROSEPLUS_TRUST_LOOPBACK=1`).
- **Ten wrong passwords from one address within five minutes block that address for the rest of the five minutes** (login page and API both answer 429).

### Fixed

- **`POST /api/rcon` accepts the password the docs describe.** The `password` field in the JSON body and the `X-RCON-Password` header were documented but ignored, so a script that followed the docs got 401 unless it logged in through the web form first.
- **`wp.mapgen` rebuilds the Sea Chart tiles.** It used to write a landscape diagnostic and never touched the tiles, so the "run `wp.mapgen` after updating" step from v1.3.16 did nothing (#121). The diagnostic is now the hidden debug command `wp.mapprobe`.
- **`wp.mapexport` rebuilds the tiles when the export finishes.** Before, a manual export wrote new terrain and left the old tiles on the chart until a restart. It now refuses to run with nobody online, because Windrose only loads the world when the first player joins and an export taken earlier comes back empty.
- **A new or switched world gets its own Sea Chart.** The terrain export only ran when no heightmap was on disk, so a server that changed worlds kept showing the old world's islands. Windrose+ now records the world it exported (`WorldIslandId`, in `windrose_plus_data\map_world.txt`) and exports again on the first player join after a world change.
- **Tiles are built even when nobody has the dashboard open.** The tile builder ran from a timer event that PowerShell only processes between statements, and the dashboard spends its idle time waiting for a request, so tiles appeared only once someone loaded a page. The request loop now checks for tile work every second.
- **The tile builder is found when the release zip is unpacked straight into `ue4ss\Mods\WindrosePlus`.** Both the mod and the dashboard looked only in `windrose_plus\tools` and `tools`.
- **Missing tiles at the edge of the public map are transparent instead of white** (#123).
- **The activity log goes to `windrose_plus_data\logs` on hosts that never ran `install.ps1`.** The dashboard and the PAK builder now create the folder; until then the log landed in `windrose_plus_data` with a warning.
- **`wp.help` lists the map commands under their own Map heading.**

### Changed

- **Docs match the code.** `rcon.port` and `admin.steam_ids` are marked as not used, the made-up "1 request per second" rate limit is gone from the API docs, and the README's server-query example shows the current game version.
- **CI checks every Lua file compiles**, next to the existing PowerShell parse check and the `windrose-heal` tests.

### Upgrading

Update, then restart the server and the dashboard. Run `wp.mapgen` once to redraw the Sea Chart from the terrain you already have, or `wp.mapexport` with a player online if the chart shows another world. Scripts that called the API from the server machine without a password now need the `X-RCON-Password` header.

## [1.3.17] - 2026-07-27

### Fixed

- **A game update could poison the CurveTable cache.** The builder extracts the game's CurveTable assets out of `R5\Content\Paks`, and since v1.3.16 our own override container lives in that folder and outranks the game's. So the extraction that runs after a Windrose update — exactly when the cache is thrown away and rebuilt — read back the *previously patched* values instead of the game's originals, and every later build then patched on top of already-patched source. Reproduced on a live server: with an override in place holding `Hero_DefencePwr = 200`, a fresh extraction returned 200 where the game ships 90. The builder now moves its own container out of the way before extracting, and refuses to extract at all if it cannot (a running server holds it open). Same run after the fix returns the vanilla 90.
- **An interrupted container write could leave a server that will not boot.** The stub `.pak` is what makes the engine discover the container, so writing it first meant a crash, a full disk or a killed process between that and the `.utoc`/`.ucas` left a discoverable but incomplete container — which is a fatal startup error, not an inert no-op. The three parts are now written `.ucas` → `.utoc` → `.pak` and removed in the reverse order, so any interruption degrades to "no override". Verified both ways on a live server: `.ucas` + `.utoc` with no `.pak` boots normally with the override simply absent, while `.pak` + `.utoc` with no `.ucas` fails the mount and takes the process down.
- **A build that would silently do nothing now stops instead.** Only values that differ from the documented defaults ever reach the builder, so "tables matched but nothing needed changing" means the cache already holds the configured values. That case now clears the cache and fails with an explanation rather than shipping an override with no effect.

## [1.3.16] - 2026-07-27

### Fixed

- **Every `windrose_plus.ini` setting now actually applies in-game.** The CurveTable override was written as a legacy `.pak`. Windrose keeps those assets in an IoStore container, and UE5 resolves such packages through the container package store, so the override mounted but was never read — the whole advanced-INI surface (player stats, talents, weapons, food, gear, creatures, co-op scaling, swimming, rest, hearth) built and byte-verified correctly and then did nothing at runtime. The builder now writes the override as an IoStore container (`WindrosePlus_CurveTables_P.utoc` / `.ucas` / `.pak`), which mounts above the game's own container. Verified on a live server: with the old legacy pak a deliberately truncated `CT_CharactersAttributes` loaded cleanly, proving the file was never read; with the container the same corruption produced an immediate serialization error for that package. Multipliers in `windrose_plus.json` were never affected — they patch loose `.json` files, where a legacy pak does win. (#92, #12, #22, #39)
- **The Sea Chart is north-up.** Terrain was drawn with world X across and world Y down, which put in-game north on the right and made the map read as mirrored against the in-game chart. Terrain tiles, the map CRS, live players, mobs, resource nodes, POI markers, the fog grid, curated overlays, island bounds and the click-to-teleport inverse now all use the same north-up mapping. Regenerate tiles with `wp.mapgen`; until you do, the viewer keeps the old layout so markers stay on the terrain. (#114)
- **Disabled multipliers are labelled everywhere they are printed.** `wp.status` echoed `stack_size`, `crop_speed` and `weight` as if they applied. All three commands that print multipliers (`wp.status`, `wp.config`, `wp.multipliers`) now suffix `(disabled)` on keys the PAK builder skips. The keys and their values stay in the output so anything parsing it keeps working.
- **The builder refuses to write a half-replaced CurveTable container.** A running server holds the mounted `.ucas` open. The build checks that before it starts and stops with a clear "stop the server first" message instead of leaving a `.utoc` without its `.ucas`.
- **Multipliers are documented where they actually work.** The config reference described multipliers under `windrose_plus.ini` `[Multipliers]`, which the PAK builder explicitly ignores with a warning. That table now lives under `windrose_plus.json`, and the INI section says what it is: ignored.
- **Release notes no longer open with "Bug fix and improvement release."** That line was hardcoded onto every release, including feature releases. Release bodies now lead with the CHANGELOG section for the tag.
- **Removed the dead Integrations link.** The linked Windrose Server Manager repository is gone (404).
- **Documented that the moderation commands need `WindrosePlusNative`,** which the installer does not enable as of v1.3.15. Without it, `wp.kick` / `wp.ban` / `wp.unban` queue a request nothing consumes.

### Changed

- **`SECURITY.md` points at GitHub's private vulnerability reporting** instead of an email address that did not resolve. Private reporting is enabled on the repository.
- **Removed the `features` block from `windrose_plus.json`.** `unlock_all_recipes` and `unlock_all_ships` parsed and merged since v1.0.0 but were never wired to anything. A config key that does nothing is worse than no key.

### Added

- **`SECURITY.md`.** Where to report a vulnerability privately, and what is in and out of scope for Windrose+ specifically (dashboard/RCON auth, path traversal, command injection, generated-override escalation).
- **The 11 undocumented commands are now in `docs/commands.md`.** `wp.tp`, `wp.jump`, `wp.gravity`, the `wp.kick` / `wp.ban` / `wp.unban` / `wp.listbans` moderation set, and the hidden `wp.fields` / `wp.methods` / `wp.peek` / `wp.modreload` debug commands. All 43 registered commands are now covered.
- **`windrose_plus.json` sections `multipliers`, `rcon`, `query`, `admin`, and `poiscan` in the config reference.** Previously only `server` and `livemap` were documented for that file.
- **`-EngineVersion` on `WindrosePlus-BuildPak.ps1`** for the IoStore conversion. Auto-detected from the server logs, defaulting to UE5_6.

### Documentation

- The README and config reference say plainly that INI settings need v1.3.16 or newer, and why. Recovery and troubleshooting steps cover all three container files.
- `docs/commands.md` samples show the `(disabled)` markers.
- `cpp-mods/README.md` lists `WindrosePlusNative` and states which C++ mod the installer actually enables.
- `CONTRIBUTING.md` says what to include in a bug report and points questions about a rented server at the host instead of the issue tracker.
- Stale examples corrected: the query-response sample reported `1.3.4`, and `wp.version` / `wp.status` samples reported `Windrose+ v1.0.0` instead of the `WindrosePlus v<version>` string the command actually prints.
- Normalized the changelog's `Docs` / `Notes for the next release` headings to `Documentation` / `Notes`.

## [1.3.15] - 2026-07-09

### Fixed

- **Hold native moderation out of normal startup.** `WindrosePlusNative` is no longer installed or enabled automatically while the native helper is revalidated against the current Windrose dedicated-server build. Existing installs also remove its `mods.txt` entry during upgrade. Lua/dashboard features and `HeightmapExporter` remain enabled normally.

## [1.3.14] - 2026-06-22

### Added

- **Server-side moderation: kick and ban.** New `WindrosePlusNative` C++ mod adds working `wp.kick`, `wp.ban`, `wp.unban`, and `wp.listbans` commands. Kicking calls the player controller's return-to-menu path natively (which UE4SS Lua cannot reach), and the ban list is enforced on a timer so banned names are removed when they rejoin. Bans persist in `windrose_plus_data\wpn_bans.txt`. (#37)

## [1.3.13] - 2026-06-22

### Fixed

- **Strip UE4SS diagnostic dumpers during install.** The installer now removes `MappingsDumperMod`, `WindroseNativeProbe`, and `MapMaterializerExporter` from automatic startup when present. These tools are useful for development research, but normal Windrose+ servers should boot only Windrose+, `HeightmapExporter`, and the safe UE4SS support mods.

## [1.3.12] - 2026-06-22

### Fixed

- **Stopped auto-loading the experimental native probe.** The v1.3.11 probe remains available as a manual research DLL, but the installer now keeps `WindroseNativeProbe` out of `mods.txt` and removes any existing auto-load entry. Normal installs continue to load Windrose+ and `HeightmapExporter`; the hidden `wp.nativeprobe` command now explicitly requires manually enabling the experimental C++ mod on a test server. (#18, #37, #38, #56, #86, #106)

## [1.3.11] - 2026-06-22

### Changed

- **Improved the native probe dump for runtime research.** `WindroseNativeProbe` now writes a complete lightweight `classIndex` for every matching runtime class, then emits detailed property/function data for the most relevant R5, player, inventory, storage, item, chat, and network classes first. This keeps generic engine ability classes from crowding out the Windrose-specific objects needed for the native-helper research behind the blocked admin features, and early boot trigger files now wait for a short native warm-up before scanning. (#18, #37, #38, #56, #86, #106)

## [1.3.10] - 2026-06-22

### Added

- **Added a bundled read-only native probe for blocked runtime research.** `WindroseNativeProbe` is now installed alongside `HeightmapExporter` and can be triggered with the hidden `wp.nativeprobe` command. It writes `windrose_plus_data\native_probe.json` with class/property/function summaries for player, inventory, storage, progression, chat, and network-related runtime objects. The probe is read-only and exists to unblock the native-helper research behind give XP/points, give item, kick/ban, broadcast, storage locking, and runtime inventory multiplier work without using unsafe Lua UObject traversal. (#18, #37, #38, #56, #86, #106)

### Changed

- **CurveTable PAK builds now leave a host-side patch manifest.** When food/weapon/gear/entity INI overrides are baked, the builder writes `windrose_plus_data\.windroseplus_curvetables_manifest.json` listing the exact rows and values that passed byte verification, and `/api/pak-status` returns a compact summary. This makes reports like "food changes built but did not apply in-game" easier to separate into parser/PAK issues versus runtime mount/load-order issues. (#92)

## [1.3.9] - 2026-06-22

### Changed

- **Player status output now includes live-session disambiguators.** `server_status.json`, `wp.players`, and player-targeted admin commands now expose/accept Windrose's server-local `PlayerState.PlayerId` as `player_id` / `session_id` / `player:<id>` when available. This helps server-manager tools target one of two online players with the same display name. It is explicitly session-local and not a persistent Steam ID, so permanent ban identity remains blocked on native/network-id work. (#37)
- **Storage hook research now lists the current pre-transfer candidates.** The research note records the gameplay ability, requirement, and inventory-view paths found in the current dedicated-server assets, while keeping chest locking marked unsupported until a live pre-change denial hook is proven. (#56)
- **Food CurveTable troubleshooting now includes generated-PAK verification steps.** The README and food config reference explain how to confirm `CT_Food_GE_Values` was packed and why a full server-process restart is required before in-game food values can change. (#92)

## [1.3.8] - 2026-06-21

### Added

- **Sea Chart curated-overlay calibration.** `livemap.overlay_transform` in `windrose_plus.json` can now shift, scale, rotate, flip, or swap X/Y for curated layout/runtime overlay data without moving generated terrain tiles, live players, mobs, live resource nodes, teleport clicks, or raw save overlays. This gives self-hosted admins a safe way to correct provider overlays that are consistently offset from the generated terrain. (#119)

## [1.3.7] - 2026-06-21

### Fixed

- **Harvest yield now covers root-level resource-spawner collections.** Current Windrose dedicated-server builds include some resource spawner assets with a top-level `Collection[]` instead of `Variants[].Collection[]` (for example several tree and pickup-resource collections). The multiplier PAK builder now scales `Amount.Min/Max` in both schemas, so `harvest_yield` is applied consistently across resource spawner assets instead of silently skipping the root-collection shape. (#113)

## [1.3.6] - 2026-06-21

### Fixed

- **Public Sea Chart now loads self-hosted vendor assets without dashboard auth.** `/public-map` already allowed unauthenticated access when public map sharing is enabled, but the page's local Leaflet CSS/JS and fonts under `/vendor/` still hit the dashboard auth gate after v1.3.3 removed third-party CDN dependencies. The dashboard HTTP server now serves `/vendor/*` with the same canonical-path containment used for `/catalog/*`, so public map links render correctly without exposing private API routes. (#117)

## [1.3.5] - 2026-05-19

### Fixed

- **Dashboard `/login` now accepts `multipart/form-data` in addition to `application/x-www-form-urlencoded`.** Scripted callers using `curl -F password=...` were silently rejected by the login form because the handler only parsed urlencoded bodies and treated multipart bodies as a single un-decoded blob, so `formPassword` ended up empty and the page re-rendered with "Invalid password". Both content types now produce the same field extraction and session cookie. The browser form behavior is unchanged (still urlencoded). (#108)

## [1.3.4] - 2026-05-12

### Fixed

- **Sea Chart now renders local POIScan and live entity data without a layout-runtime provider.** The v1.3.x map UI documented POIScan as the self-hosted fallback, but the frontend never fetched `pois.json`, and the live-map route only rendered players. The dashboard now exposes `/api/pois` / `/api/public/pois`, renders POIScan actor markers in the Layers panel, and restores live mobs plus resource nodes from `livemap_data.json` (#91, #67).
- **POIScan now sanitizes non-JSON actor fields before writing `pois.json`.** The first scan after server start can briefly expose UE userdata fields in actor-derived values; the scanner now drops/coerces those fields, logs the exact payload path once, and still writes the rest of the scan instead of aborting with `json.encode failed: unexpected type 'userdata'` (#93).

## [1.3.3] - 2026-05-11

Dashboard hardening pass. Closes a public-DoS surface on the layout-runtime route, persists dashboard logins across restarts, drops third-party CDN dependencies, tightens HTTP semantics, and refreshes the docs.

### Security

- **Auth-gate `/api/layout` and `/api/layout/runtime`.** Both routes previously sat above the auth check, so any unauthenticated client reachable on the dashboard port could trigger the local layout scan plus a 25–30 s outbound runtime fetch against the configured layout provider — and the GET-then-POST seeding path leaked the server's layout fingerprint to that provider with no caller verification. Moved both routes into the authenticated switch. Added `/api/public/layout` and `/api/public/layout/runtime` in the public-map block so the public Sea Chart still gets the curated overlay layers, gated by the same `livemap.public.token` mechanism that already protects `/api/public/livemap`.
- **Canonical static-file path containment.** The static branch used a `\.\.` substring regex that rejected innocent filenames like `..hidden.txt` and didn't canonicalize before comparing. Replaced with the same `GetFullPath` + `StartsWith(webRoot + sep, OrdinalIgnoreCase)` pattern `/catalog/` already uses.
- **Loopback bypass for trusted same-host proxies.** Requests from `127.0.0.1`, `::1`, and IPv4-mapped IPv6 forms (`::ffff:127.0.0.1`) skip the auth gate. Restores same-host proxy integrations that call `/api/layout/runtime` over loopback after the auth-gate move above; those integrations already authenticate users upstream. Source IP is not spoofable for TCP without LAN-level MITM.

### Changed

- **Persist dashboard session secret across restarts.** `$sessionSecret = [Guid]::NewGuid()` regenerated on every dashboard launch, so every restart logged everyone out. The 32-byte secret is now persisted to `windrose_plus_data\dashboard_session.key`. Tokens embed a 4-byte password epoch derived from `SHA256(currentRconPassword)`; `Test-SessionToken` rejects tokens whose epoch doesn't match the live password's epoch — so dashboard restarts preserve logins, but rotating the RCON password kills outstanding sessions immediately. Token format changes from `wp_session:$ts:$hash` to `wp_session:$epoch:$ts:$hash`; anyone holding an old cookie gets one re-login prompt on upgrade.
- **`/api/config` re-reads `windrose_plus.json` from disk on each request** instead of serving the cached startup config. Live edits (multiplier tweaks, public-map toggle, RCON password rotation) reflect immediately, matching the behavior `Get-CurrentRconPassword` already had.
- **`/api/commands` sourced from the live Lua command registry** via a new `windrose_plus_data\commands.json` file written by `Admin.writeCommandsJson()` on `Admin.init()`, after `wp.mapgen` / `wp.mapexport` registration, and on every `API.registerCommand()` call. The old hardcoded list in the PowerShell server had drifted to 27 entries while Lua actually registered 36; mod-registered commands now surface in the dashboard autocomplete the moment they're registered. A 3-entry bootstrap list (with `bootstrap: true` marker) is served for the brief window before the Lua side has written the file.
- **Self-host Leaflet and Google Fonts.** Dashboard and Sea Chart no longer fetch Leaflet from `unpkg` or fonts from `fonts.googleapis.com` at load time. Both are vendored under `server/web/vendor/` (~576 KB total) and served by the existing static branch. Closes the failure mode where corporate firewalls, AV, and Defender SmartScreen blocked the CDNs and broke the UI, removes the per-load leak to Google and Cloudflare, and isolates the dashboard from upstream CDN outages.
- **Static-file MIME types.** Added `font/woff2`, `font/woff`, and `font/ttf` to the static branch's MIME map so vendored fonts are served with the right `Content-Type`.

### Fixed

- **HTTP status codes on soft errors.** `/api/status`, `/api/livemap`, `/api/public/livemap`, `/api/mapinfo`, and `/api/public/mapinfo` now return 503 instead of `200 + {error: ...}` for missing-data states. `/api/rcon` timeout / worker-error path returns 504 instead of 200. Client `response.ok` checks now correctly distinguish success from missing-data states.

### Documentation

- Folded the five scattered Multiplier PAK callouts (Disabled keys, Save-safety warning, Emergency disable, two Troubleshooting items) into a single **Multiplier PAK safety** subsection under the multipliers feature. Install step and Troubleshooting point back to it instead of restating.
- `docs/commands.md` dropped the bogus `/api/mods` row (no such route exists), reflected the new auth state on `/api/layout` and `/api/layout/runtime`, and documented the new `/api/public/layout` and `/api/public/layout/runtime` routes. `/api/commands` description updated to note it's sourced from the Lua registry.

## [1.3.2] - 2026-05-10

Hotfix for the loot multiplier squaring bug (#94).

### Fixed

- **`loot` multiplier no longer compounds itself for items dropped through sub-table references.** `LootData[]` entries come in two distinct shapes: direct item drops (`LootItem` set, `LootTable: "None"`, where `Min`/`Max` is the per-roll item count) and sub-table references (`LootItem: "None"`, `LootTable` set, where `Min`/`Max` is the *number of times to roll the referenced sub-table*). The patcher was scaling `Min`/`Max` on both, which multiplied with the scaling already applied to the sub-table's own item entries — producing `loot=2.0 → 4x`, `loot=8.0 → 64x` for any drop reached through a sub-table reference (Plague Thralls / Senkamati mobs, ship debris, several mineral nodes). Direct drops like Ancient Scraps scaled correctly. The fix skips sub-table reference entries in all three loot/harvest passes (main loot, foliage, pickup) so the per-roll count and the roll count don't compose multiplicatively.

## [1.3.1] - 2026-05-10

A polish release on top of v1.3.0: a real fix for `wp.playerinfo` health/vitals, multi-word display-name targeting, a clearer Sea Chart empty-state for self-hosters without a layout runtime provider, and a docs pass.

### Fixed

- **`wp.playerinfo`, `wp.health`, `wp.pos`, `wp.playtime`, and `wp.stamina` now resolve players by display name with multi-word names.** Previously only lowercase actor IDs matched, so `wp.playerinfo HumanGenome` returned "not found" even when that player was online. Multi-word inputs like `wp.playerinfo Some Player Name` now work end-to-end.
- **`wp.playerinfo` shows real health and attribute values.** The old output ended in `Health: UObject: 0x...` because the read pointed at a non-FProperty on `HealthComponent`. Vitals, stats, combat, and progression are now read from `PlayerState.R5AttributeSet` as `FGameplayAttributeData` structs and rendered as `HP / Stamina / Recovery / Corruption`, a 6-stat grid (`Str / Agi / Prec / Mas / Vit / End`), a combat row (`Attack / Defense / Crit / CritDmg`), and a progression row (`talents / stat upgrades`).
- **`_getPlayers` keeps the R5Character fallback.** PlayerController enumeration is primary (with `Admin._isConnected` filtering out disconnected/spectator PCs), and an R5Character actor sweep is reached as a fallback when the PC enumerator returns empty (issue #67-class installs).
- **Position reads are async-safe.** Info commands now read positions from the LiveMap snapshot first (game-thread-collected), then the replicated movement struct, then the root component — no UFunction calls from the async dispatch path.
- **`wp.stamina` resolves players by display name and reads stamina from `R5AttributeSet`.** It was the only info command still matching lowercase actor IDs exactly and reading from the legacy `StaminaComponent`/`HungerComponent`/`ThirstComponent` actor components, which return nothing on current GAS-based builds.
- **Sea Chart shows "Curated overlay not configured — see docs/config-reference.md"** in the Layers panel when `/api/layout/runtime` returns the unconfigured-provider response, instead of leaving the world map / resources / scanner sections silently empty or labeled "unavailable" (#91).

### Added

- **`docs/config-reference.md` documents the Layout Runtime Provider HTTP contract.** Full GET (`?layout=<fingerprint>`), seeding POST, and response payload shape (`runtime.markers`, `runtime.layout.nodes[*].manualPoiMarkers`, `runtime.layout.nodes[*].polygons`, edges) so self-hosted operators can stand up their own provider.
- **README troubleshooting** has a dedicated entry for the "Curated overlay not configured" state with a pointer to the provider docs.
- **`wp.players` output adds the display name parenthetically next to the canonical actor ID** so admins can recognize who's who at a glance: `1. BP_R5Character_C_2147419648 (HumanGenome) @ -52090, -482978, 205`.

### Documentation

- Refreshed the README Sea Chart screenshots: full-size, full HTTP panel chrome around the map, default Layers panel state, and an Items panel example. Dropped the advanced live-save and item-detail comps from the README hero strip.

## [1.3.0] - 2026-05-08

Windrose+ v1.3.0 is a Sea Chart and recovery release: a richer map UI, full item catalog, optional live-save overlays, public-map parity, and safer multiplier-PAK recovery.

### Sea Chart

- Reworked the Sea Chart with clearer POI, quest, player, mine, resource, and saved-player icons.
- Added richer popups, cleaner tooltips, themed scrollbars, and non-overlapping Search, Layers, and Items panels.
- Added global search across map markers, quests, POIs, resources, descriptions, and the item catalog.
- Rebuilt Layers into useful groups with All, None, Default, and per-section Show / Hide controls.
- Added optional layout-graph junction lines when layout runtime data is available.
- Improved saved-player popups with friendly names when available, nearest-island context, quest flags, and copy buttons.

### Items

- Expanded the bundled catalog to 840 indexed items, 468 items with drop records, and 557 icon files.
- Added group, type, rarity, and tier filters with icon-backed dropdowns.
- Added detailed item pages with recipes, stations, ingredient/output icons, vendor trades, construction uses, drops, and useful copy buttons.
- Linked item drop sources back to map locations when matching layout data is available.
- Added 13 resource types and 63 terrain-template resource zones as authored resource hints.

### Live Save

- Added optional `windrose_plus_data/runtime_overlay.json` support for chests, buildings, saved player positions, quest flags, fog reveal, island runtime state, static actor rows, and scenario rows.
- Added authenticated and public-token runtime overlay routes.
- Kept `/public-map` aligned with the authenticated Sea Chart for catalog, layout, resource, item-source, and optional live-save overlays.

### Server Safety

- Added `WINDROSEPLUS_DISABLE_MULTIPLIER_PAK=1` to remove/skip generated multiplier PAKs while keeping the dashboard, RCON, Sea Chart, mods loader, and CurveTable PAK support available.
- Added config-only layout runtime wiring through `WINDROSEPLUS_LAYOUT_RUNTIME_URL` or `server.layout_runtime_url`.

### Fixed

- Linux/macOS PowerShell hosts no longer fail multiplier-history writes on the Windows-only `File.Replace` path.
- PAK-builder state now lives under `windrose_plus_data\` instead of `R5\Content\Paks`.
- Disabled compatibility multipliers no longer create generated multiplier PAK output.
- Single-yield harvest drops round correctly after multiplier math.
- Items and Layers panels no longer stack over each other awkwardly.

## [1.2.0] - 2026-05-06

### Added

- **`/api/layout` and `/api/layout/runtime` endpoints on the WP+ HTTP server.** `/api/layout` runs the new `Get-LayoutFingerprint.ps1` scanner against `R5\Saved\SaveProfiles\<world>\` and returns the layout fingerprint (SHA-256 of the .sst manifest), seed, world preset, and terrain placements (52 entries on a typical world, with center x/y/z and bounds). `/api/layout/runtime` can POST that scan to a configured layout-runtime provider, then GET the curated overlay (nodes, manualPoiMarkers, biomes, top-level markers) and serve a fingerprint-scoped on-disk cache. On provider 5xx / 429 / network error the route falls through to the cached payload (`stale: true`) instead of failing the page. Hosting panels and integrators can use this to render POI / quest / biome / shipwreck / camp / dungeon overlays in their own map UIs.
- **`Get-LayoutFingerprint.ps1` scanner library** (`server/lib/`). Pure-PowerShell `.sst` byte parser. Walks the RocksDB save tree and emits the `layoutFingerprint` and `terrainPlacements` shape needed by compatible layout-runtime providers. No native dependencies, no Node, no Chromium relay.

### Fixed

- **Sea Chart loaded blank until hard-refresh.** The page used to fetch `/api/mapinfo` once and give up if the response wasn't ready yet, so anyone watching the dashboard while a fresh world was still generating tiles saw an empty Leaflet canvas with no recovery. The manifest fetch now retries every 3 seconds for up to 3 minutes, and after the layer is mounted a 10-second interval calls `tileLayer.redraw()` until generation reports complete (or 10 minutes elapse), so newly written tiles paint without a manual refresh. Both the authenticated dashboard map and the public `/public-map` livemap got the same treatment.

## [1.1.24] - 2026-05-05

### Fixed

- **53 orphan icon references in the bundled items catalog.** 13 unique icon basenames in `items_full.json` pointed to WebP files that do not exist in the bundled icon set. Browser dev tools logged a 404 for each row that referenced one. The data fix sets `iconRef` to `null` for affected items so the row falls back to the empty-icon-slot path that the dashboard already handles cleanly. No more 404s in the network panel during the Items overlay flow.

## [1.1.23] - 2026-05-05

### Added

- **Items catalog overlay on the embedded Sea Chart.** A new "Items" button on the dashboard's Sea Chart opens a slide-in panel listing every item in the game (378 entries) with name, rarity, stack size, drop-source count, and icon. Search by name / id / category / rarity. Click any item to drill into a detail view that shows the description and every drop source (NPC or chest, drop chance, quantity range). The catalog (1.3 MB JSON + 227 WebP icons, ~14 MB total) ships in `WindrosePlus.zip` under `server/web/catalog/v1/`, so the overlay works on offline / firewalled servers — no third-party CDN dependency. The catalog is generic Windrose game data, identical on every server.
- **`/catalog/*` static-file route on the dashboard HTTP server.** Catalog assets serve without authentication so public Sea Chart viewers (`/public-map?token=...`) can browse the catalog too. The route uses canonical-path containment (`Path.GetFullPath` + ordinal-case `StartsWith` on the resolved catalog root) so a hostile request can't escape the catalog dir.

### Notes

- 53 items reference 14 icon basenames that don't ship with v1.1.23. Affected items still render in the list (with an empty icon slot); only the icon is missing. Will be filled in as the catalog re-extraction sweeps additional asset paths.
- The `_summary.json` file in the catalog dir documents what was extracted and how many of each kind.

## [1.1.22] - 2026-05-05

### Fixed

- **Server stuck in restart loop after a `Save-MultiplierHistory` write failure (#75).** When `[System.IO.File]::Replace` was called with an empty string for the backup-path argument, .NET threw `The value cannot be an empty string. (Parameter 'path')`, the build aborted with exit 4, and on Linux/Docker the container restarted into the same failure on every boot. `Save-MultiplierHistory` now passes `$null` for the backup argument (no `.bak` is created), validates the history-file path and parent directory up front (failing with a clear message instead of cascading into the Replace exception), and wraps the write in `try/catch` with `.tmp` cleanup on failure so a stale temp file can't haunt the next run. Thanks to @duhhbzz for the patch.

## [1.1.21] - 2026-05-05

### Fixed

- **CurveTable parser drift on engine `0.10.0.5.x`.** The recent Windrose engine update changed the `CurveTable` serialization layout: the `int32 numRows` field that used to follow the property-block-terminator `None` FName was dropped. The old parser was reading the first row's FName index as `numRows`, walking only that many rows out of the actual N rows present. Symptom on affected files (`CT_OtherGEValues`, `CT_CharactersAttributes`, `CT_Mob_StatCorrection_CoopBased`, `CT_RestGameplayEffectCurves`, `CT_Weapon_GE_Values`, `CT_Food_GE_Values`, and others): only the first 9 rows would parse, the rest silently dropped, so any CurveTable-driven multiplier (swim damage, bleed DPS, weakness duration, hearth regen, weapon shared values, food regen) silently failed to apply at runtime. The parser now probes both layouts and walks rows until exhausted, terminating only when the next FName fails row-name validation. Validated against engine `0.10.0.5.120`: `CT_OtherGEValues` now reports 51 rows (was 9) and all critical sliders parse with correct byte offsets and values.

## [1.1.20] - 2026-05-04

### Fixed

- **Game-directory detection on Windrose engine `0.10.0.5.120`.** Facepunch removed `R5\ServerDescription.json` from the dedicated server distribution in this update, which was the single sentinel WindrosePlus used to confirm a candidate path was the game root. Detection silently fell back to `.\` (process working directory), which on UE4SS sets `<gameRoot>\R5\Binaries\Win64\ue4ss\` — leaving every WindrosePlus path (`windrose_plus_data\`, RCON spool, status/livemap/POI writers) pointing inside `ue4ss\` where Apache's spawning user has no write permission. Symptom in `UE4SS.log`: `WARN: Could not detect game directory` followed by `windrose_plus_data not writable — activity log disabled`. The check now probes `R5\Content\Paks\pakchunk0-WindowsServer.pak` first and `R5\Binaries\Win64\WindroseServer-Win64-Shipping.exe` second; the legacy `ServerDescription.json` is kept as a third fallback so older self-hosted installs on `0.10.0.3.104` and earlier still match.
- **`ExecuteInGameThread` queue starvation cascade triggered by the same engine update.** The `_readUe4ssSettings()` probe constructed its path as `gameDir + R5\Binaries\Win64\ue4ss\UE4SS-settings.ini`. When game-directory detection failed and `gameDir` was `.\`, that path resolved to a non-existent location nested two levels too deep — the read returned nil, `_detectExecuteInGameThread()` defaulted to "available", and dispatched closures piled up against `HookEngineTick = 0` / `HookUObjectProcessEvent = 0`. The queue starved at #46 and Query, LiveMap, and POIScan all dropped into degraded mode within ~24 seconds of boot. The settings probe now derives its absolute path from `debug.getinfo` so it stays decoupled from game-directory detection: a future engine bump that breaks the sentinels will not silently flip dispatcher detection from "hooks disabled" to "hooks unknown / assumed available".

### Notes

- PAK multipliers (loot, xp, harvest, inventory and friends) were unaffected by these bugs; the failure was localized to the Lua runtime layer.

## [1.1.19] - 2026-05-04

### Added

- **Per-resource harvest yield via `windrose_plus.harvest.ini` (#53, #71).** Optional INI that adds per-resource multipliers stacking multiplicatively on top of `multipliers.harvest_yield`. Set `Wood = 5.0` + `harvest_yield = 1.0` to get 5x wood and 1x everything else; combine with a non-default `harvest_yield` to scale every resource by the base value and selected resources by an additional family-specific multiplier. Covers wood, bark, plant fiber, stone, clay, ash, sulfur, copper ore, iron, charcoal, and the foliage-table animal drops (feather, fat, leather, horns, bezoar). Family detection reads the `Resource_<Name>_T<digit>` token out of each loot entry's path and is case-insensitive. Contextual destroy scores (segmented trees → Wood, copper-cave digs → CopperOre, iron-cavern digs → Iron) are mapped to the same families so panel-driven harvest balance stays consistent across both loot tables and contextual spawners. Per-resource keys with zero matches surface a `Per-resource keys with zero matches` warning in BuildPak output so typos like `Wod = 5.0` don't silently no-op. Drops `windrose_plus.harvest.default.ini` as the template; rename to `.ini` to activate. Original implementation by @Nightreaver, follow-up patches and CT-list / diagnostic-warning fixes for shipping safety on top.

### Fixed

- **Harvest INI no longer trips the CurveTable parser.** The first cut of the per-resource harvest feature added `windrose_plus.harvest.ini` to the same INI list used to detect "is there CurveTable customization in play?" That made a harvest-only install (no entities/weapons/food/gear customization) report `ct_config_present = true` and emit a `Default INI missing; cannot evaluate CurveTable config` warning when `windrose_plus.default.ini` was absent. CT-relevant INIs and rebuild-input INIs are now tracked separately in both `WindrosePlus-BuildPak.ps1` and the `/api/pak-status` endpoint; harvest still invalidates the build hash so edits trigger a rebuild, but it no longer drives the CT detection path.
- **`Read-HarvestIni` now warns on lines it can't parse.** A line like `Wood = 5x` (or any value that fails `[double]::TryParse`) used to be dropped silently, leaving admins wondering why their multiplier didn't take. The reader now emits a `Write-Warning` for both empty values (`Wood =`) and non-numeric values (`Wood = 5x`) so the misformatted line shows up in BuildPak's stderr output.

## [1.1.18] - 2026-05-04

### Added

- **POIScan now also matches `BP_MarkerModel_*_C` actor classes.** The original `R5POIOverlapVolume` / `R5POIAudioVolume` filters captured the procgen-spawned POI volumes; the new entries (`BP_MarkerModel_ScenarioPOI_C`, `BP_MarkerModel_Quest_C`, `BP_MarkerModel_Simple_C`) capture the world-attached marker actors that mirror map-marker entries (scenario POIs, quest objectives, simple landmarks). Their actor names don't carry the `|I|...|P...|v...` pipe-encoded metadata, so structured fields stay nil for those entries — but the world transform via `K2_GetActorLocation` and the raw class + full actor name still get recorded, which is enough for a dashboard POI overlay.
- **Per-class match counter in the POIScan output.** `pois.json` now includes a `class_counts` map alongside `kind_counts`, and the `poiscan.scan.done` event includes a `matched_classes` field. Both are indexed by the literal UE class name (`R5POIOverlapVolume`, `BP_MarkerModel_ScenarioPOI_C`, etc.) so server admins can see which actor classes are actually present in their world without re-grepping the daily JSONL.

## [1.1.17] - 2026-05-04

### Added

- **POIScan observability events.** `poiscan.gate`, `poiscan.scan.start`, `poiscan.scan.done`, and `poiscan.scan.fail` records are now written to the daily JSONL activity log so server admins can see whether the scheduled POI scan is firing and, if not, which gate is blocking it. Per-reason gate events are throttled to one per five minutes per reason, so an idle server logs roughly twelve `idle_no_players` lines per hour rather than one per tick. Lifecycle events (start / done / fail) are unthrottled because each scan is a 4-hour event under normal operation.

## [1.1.16] - 2026-05-04

### Changed

- **`wp.config` and `wp.multipliers` now mark disabled multiplier keys as `(disabled)`** when the server owner has set a non-default value. The PAK builder skips `stack_size`, `weight`, `inventory_size`, `points_per_level`, and `crop_speed` for save-safety reasons, but the in-game echo previously reported parsed values without indicating they were no-ops, leading to "I set stack_size=3 but in-game stacks are unchanged" reports (#70). The `wp.doctor` warning already surfaced this; the basic config readout now does too.

### Added

- **Multiplier downgrade ratchet for `xp` (#69).** Lowering the `xp` multiplier under a saved character whose level / talent / stat allocations were earned at the higher value causes Windrose's save validator to reject the character on next login (`RewardLevel < CurrentLevel`), with no clean rollback path. The PAK builder now tracks the highest historically applied value of save-state-baking multipliers in `R5/Content/Paks/.windroseplus_multiplier_history.json` and refuses to rebuild with a lower value unless `WINDROSEPLUS_ALLOW_DOWNGRADE=1` is set in the environment.
  - Only `xp` is currently ratcheted because that is the only save-baking key the PAK builder actively applies. The other potentially save-baking keys (`points_per_level`, `inventory_size`, `stack_size`, `weight`, `crop_speed`) are skipped by the builder for unrelated save-safety reasons; if any is unblocked in the future the ratchet list will grow with it.
  - Persistence is atomic (write to `.tmp` + `[System.IO.File]::Replace`), gated on a successful non-dry build, and applied on both the hash-skip success path and the full-build success path. Build exits with code 3 on a refused downgrade and code 4 if the history file cannot be persisted.

## [1.1.15] - 2026-05-03

### Fixed

- **Harvest yield now applies to pickup-resource loot tables.** Sulfur pickup chests, salt rocks, mushrooms, shells, dodo eggs, and other items in `LootTables/PickupResource/*.json` were only being scaled by the loot multiplier, leaving full-node sulfur drops at roughly base × loot × 1 instead of base × loot × harvest_yield. The pickup-resource pass now stacks on top of the loot pass like the foliage pass already does.

## [1.1.14] - 2026-05-01

### Added

- Added an opt-in public Sea Chart at `/public-map` for server owners who want friends to view the map without exposing the dashboard console. It is disabled by default, supports an optional share token, and exposes only map data and tiles.

### Fixed

- Movement/admin commands that target players now accept the same actor IDs shown by `wp.players`, in addition to display names.

### Documentation

- Clarified README multiplier examples so disabled compatibility keys such as `stack_size` are not shown as active server-side multipliers.

## [1.1.13] - 2026-04-30

### Fixed

- **Query/LiveMap no longer get stuck in degraded mode when UE4SS exposes `ExecuteInGameThread` but the selected dispatcher hook is disabled.** Windrose-safe UE4SS settings keep both EngineTick and ProcessEvent hooks off, which meant `ExecuteInGameThread` accepted queued callbacks that never ran. Windrose+ now detects that inert configuration at startup and uses the existing direct writer fallback instead of permanently reporting `execute_in_game_thread_starved`, restoring dashboard player counts, active/idle mode, and Sea Chart updates on installs using those safe UE4SS hook settings.

## [1.1.12] - 2026-04-30

### Fixed

- **Dashboard player detection now falls back to connected `R5Character` actors.** Some dedicated hosts expose online players to RCON commands such as `wp.players`, but the dashboard Query/LiveMap writer sees an empty `PlayerController` list or controllers that fail the connected check. Query now falls back to the same character-backed detection path used by `wp.players`, which restores the crew list, player count, and Sea Chart player rows on that host class.

## [1.1.11] - 2026-04-29

### Fixed

- **Harvest yield now applies to all foliage/resource loot tables.** Wood, shipwreck debris, copper/iron nodes, and related resource props use `LootTables/Foliage/*.json`; the previous fix only covered mineral-prefixed tables. These foliage tables now stack `harvest_yield` on top of the normal loot multiplier instead of staying near vanilla.

## [1.1.10] - 2026-04-29

### Fixed

- **Disabled crop-speed PAK patching.** Live crash logs showed non-default `crop_speed` can trip Windrose's crop timing validator and stop the server for data inconsistency. The key still parses and appears in status for backward compatibility, but Windrose+ no longer writes crop timing overrides until a safe path is found.

## [1.1.9] - 2026-04-29

### Added

- **SEA CHART click-to-teleport.** The dashboard now adds a TELEPORT action on each online player row. Arm a player, click the SEA CHART, and Windrose+ sends `wp.tp` with a heightmap-derived Z so the player lands above the selected terrain.
- **`wp.tp [player] <x> <y> [z]`.** Adds an admin teleport command using `K2_SetActorLocation(..., bTeleport=true)`. Dashboard calls always send Z to avoid ambiguous numeric player names; manual RCON callers can still omit Z to preserve the player's current height.
- **`/api/terrain_height?x=&y=`.** Adds a dashboard API endpoint that samples the exported heightmap files and returns ground Z for click-to-teleport.

### Fixed

- **On-ship player and pawn positions no longer render at world origin.** Query and LiveMap now prefer `K2_GetActorLocation()` before falling back to `ReplicatedMovement.Location`, fixing player, AI ship, crew, and mineral marker positions when actors are attached to moving parents.
- **Teleport-triggered map refresh stays on the safe writer path.** `wp.tp` now requests the next LiveMap write through a flag consumed by `LiveMap.writeIfDue()` instead of collecting UObjects directly from the RCON command handler.

## [1.1.8] - 2026-04-29

Targets [#33](https://github.com/HumanGenome/WindrosePlus/issues/33), the GPortal-class ship/AI rubber-banding that disappears when Windrose+ is disabled.

### Fixed
- **Removed the movement hot-path hook.** Windrose+ no longer registers `R5MovementComponent:ServerSaveMoveInput`, which UE4SS has to bridge into Lua on every player movement RPC before the callback body can return. Active/idle mode now comes from the periodic Query/LiveMap player poll, avoiding that per-movement game-thread tax entirely.
- **Moved normal Query/LiveMap file writes off the game-thread closure.** UObject reads still happen on the game thread, but the JSON payload is queued and flushed by the async driver on the next tick. This keeps `server_status.json` and `livemap_data.json` current without doing disk I/O on the simulation thread.

## [1.1.7] - 2026-04-29

Targets [#46](https://github.com/HumanGenome/WindrosePlus/issues/46) and the same dashboard-stale reports in [#47](https://github.com/HumanGenome/WindrosePlus/issues/47). Affected hosts boot Windrose+ v1.1.6 cleanly, keep the RCON loop alive, and keep writing `tick.beat`, but `server_status.json` and `livemap_data.json` never appear. @kohanis instrumented the dispatcher and confirmed the key failure mode: `pcall(ExecuteInGameThread, fn)` returns `ok=true`, but the queued closure body never runs. That leaves `mode` stuck on `boot` and the dashboard waiting for a server ledger forever.

### Fixed

- **Degraded snapshots for starved `ExecuteInGameThread` queues.** `dispatchTick` now requires two consecutive stale observations before declaring a writer starved. When that happens, Query and LiveMap no longer run their UObject-reading collectors on the async RCON thread. Instead, they write file-only degraded snapshots with `degraded=true`, `mode="degraded"` for status, `degraded_reason="execute_in_game_thread_starved"`, and `cache_age_sec` when a last-known good snapshot exists. If no good snapshot was ever written, the fallback writes an empty no-UObject snapshot so dashboards stop showing "Awaiting server ledger" indefinitely.
- **Stale queued closures are cancelled.** Each writer dispatch carries a generation token. Once a writer enters degraded mode, any old `ExecuteInGameThread` closure that eventually drains sees the generation mismatch and returns without writing over the degraded snapshot.
- **POIScan and third-party tick callbacks stay safe.** POIScan is suppressed in degraded mode instead of walking actors off-thread. `runModTicks` is excluded from the degraded fallback entirely, so third-party callbacks registered through `WindrosePlus.API.registerTickCallback` keep the original game-thread semantics. If the UE4SS queue is starved, those callbacks resume only if the queue starts draining again or the server is restarted.
- **Added `LiveMap.forceWrite()`.** The force-write helper from @brazerZa's #48 contribution is included for future dashboard/API refresh flows; the RCON-command callsite from that PR is intentionally not included because it would still collect UObjects from the async thread on affected hosts.

## [1.1.6] - 2026-04-28

Targeted at the server-stutter cohort tracked in [#33](https://github.com/HumanGenome/WindrosePlus/issues/33). Eight-plus self-hosted operators have reported game-thread stutter / rubber-banding when 2+ players are online; @James-Wilkinson narrowed the cause with a controlled experiment on GPortal — disabling the runtime mod after applying multipliers eliminated the lag while leaving the PAK patches in place, proving the writer dispatch path was the culprit. This release reduces the per-tick cost via interval relaxation and gives constrained hosts an explicit lever to disable individual writers.

A more invasive async-handoff refactor (move JSON encode + file I/O off the game thread to a `LoopAsync` flusher) was prototyped and dropped during pre-release review — Lua 5.1 does not give cross-OS-thread happens-before guarantees for table-field publication, and UE4SS does not expose a VM lock to bridge that. Revisiting in a future release with a native queue or mutex.

### Added

- **Per-writer enable flags + interval overrides.** `[query] enabled / interval_ms / idle_interval_ms`, `[livemap] enabled / player_interval_ms / entity_interval_ms`, and `[poiscan] enabled / refresh_seconds` are now honored in `windrose_plus.json`. Constrained hosts (low-tier shared, single-vCore slices, GPortal-style) can disable individual writers to drop the per-tick game-thread cost while keeping RCON, admin commands, multipliers, and the mods loader running. Defaults: query active 5s / idle 30s, livemap player 5s / entity 30s, poiscan refresh 4h. Existing configs that explicitly set old keys keep working — Lua defaults fill missing sections.

### Changed

- **LiveMap default intervals relaxed.** Player position writes 3s → 5s, entity (mob/node) collection 15s → 30s. Cuts the per-tick `FindAllOf("Pawn")` walk frequency in half on busy servers without a visible UI difference — the dashboard's live map polls at 5s anyway. Operators who explicitly set the old shorter intervals keep them.
- **LiveMap drives `WindrosePlus.updatePlayerCount` independently of Query.** Previously the player-count flag (which gates idle/active mode and the LiveMap zero-player short-circuit) was only updated inside `Query._collectAndWrite`. With Query disabled but LiveMap enabled, that flag would freeze and LiveMap would never see the zero-player drop. LiveMap now updates the count from the same `Query.getPlayers()` call it already makes, so each writer is independent of the others' enable state.

## [1.1.5] - 2026-04-28

### Fixed

- **`DefaultExecuteInGameThreadMethod = ProcessEvent` (set in v1.1.4) prevented unrelated UE4SS mods from loading.** With `HookUObjectProcessEvent = 0` — required to keep UE4SS' `ProcessEvent` detour out of the Windrose Shipping binary — the ProcessEvent dispatch path is also unavailable, and any UE4SS mod that calls `ExecuteInGameThread` without its own fallback (observed: `BPModLoaderMod`, `ConsoleEnablerMod`) errors out at script load. WindrosePlus survived because of the runtime fallback added in the same release (`_hasExecuteInGameThread = false` flips to direct dispatch on first failure), but admins running stacked UE4SS mods lost them. Reverted `DefaultExecuteInGameThreadMethod` to `EngineTick`. WindrosePlus's pcall-wrapped dispatcher catches the `ExecuteInGameThread` unavailable case the same way it caught it under ProcessEvent, so the v1.1.4 crash fixes from #41 still apply.

## [1.1.4] - 2026-04-28

### Fixed

- **Server crashes within 1–5 minutes of player activity ([#41](https://github.com/HumanGenome/WindrosePlus/issues/41)).** Three contributing causes were identified, all surfacing as `UE4SS.dll!UnknownFunction` at the top of the callstack. (1) `dispatchTick` could be invoked with `fn = nil` after a `RestartMod` or Lua GC pass dropped a captured upvalue; the resulting `LUA_ERRRUN` from `pcall(nil)` escaped UE4SS' own callback dispatcher as a fatal exception. The dispatcher now early-returns when `fn` is not a function, and the tick callbacks for `Query`, `LiveMap`, and `POIScan` resolve their writers lazily through `WindrosePlus._modules` at call time instead of capturing the function reference at registration time. (2) The `R5MovementComponent:ServerSaveMoveInput` `RegisterHook` callback could fire before `WindrosePlus` was fully initialised (early map load) or after a partial RestartMod, dereferencing a nil table inside a UE4SS callback dispatcher. The handler now guards against a missing `WindrosePlus`, `state`, `isIdle`, or `setMode` before any work. (3) `HookEngineTick = 1` and `DefaultExecuteInGameThreadMethod = EngineTick` are unsafe on the Windrose Shipping binary — UE4SS cannot reliably install the `UEngine::Tick` detour and `ExecuteInGameThread` dispatch can fault in C++ where no Lua `pcall` can catch it. `UE4SS-settings.ini` now disables the EngineTick hook and switches dispatch to `ProcessEvent`. Thanks to @Daxolion for the diagnosis and patch set, and to @joshua88wa, @haws1290, and @krautech for the crash reports.

### Added

- **Crash precursor heartbeat in the activity log.** The 5-minute `heartbeat` event is now joined by a 30-second `tick.beat` event that records `uptime_sec`, `mode`, `player_count`, and `last_hook_age_sec` (seconds since the last `ServerSaveMoveInput` player-pawn fire). When the Lua VM dies, the gap between the last `tick.beat` and the next `mod.boot` localises time-of-death to within 30 seconds, and `last_hook_age_sec` distinguishes "crashed mid-tick under load" from "crashed while idle" from "crashed while a player was actively moving." Adds ~1.3 MB/day to the log.
- **`module.load.fail` event for module init failures.** When a Windrose+ module's `init()` raises during boot, the failure now surfaces in the activity log with the module name and error message, alongside the existing `Log.warn` console line. Reduces the need to cross-reference UE4SS.log for boot errors when the activity log is writable.
- **`alive` flag on `player.join` / `player.leave`.** The query module already collects the corpse-state flag for each connected player; piping it through to the join/leave events is a free signal for rubber-banding-at-sea ([#42](https://github.com/HumanGenome/WindrosePlus/issues/42)) and save-corruption forensics where the character should be alive but the server saw `CurrentHealth = 0` at connect time.
- **`install.ps1` now creates `windrose_plus_data\logs\` explicitly.** Lua cannot reliably create directories on locked-down hosts, so the events module had been falling back to writing the daily log into `windrose_plus_data\` next to the legacy `events.log` whenever the subdirectory was missing. Fresh installs (and reinstalls) now have the directory pre-created so the log lands in the documented location.

## [1.1.3] - 2026-04-28

### Changed

- **Character repair tool: dead-end message replaced with actionable guidance.** When the uploaded save has spent or allocated progression nodes, `Safe` mode (correctly) refuses to edit it automatically. Previously the user-facing response just said "Safe mode will not edit it automatically" and stopped, which left users with no path forward. The message now points users to send the same zip to their server admin or hosting support so a deeper repair can be run manually.

## [1.1.2] - 2026-04-27

### Fixed

- **Idle-server async-thread crash from NPC movement keeping mode stuck on "active" ([#43](https://github.com/HumanGenome/WindrosePlus/issues/43)).** `R5MovementComponent:ServerSaveMoveInput` fires for every moving pawn including mobs and NPCs, not just players. Without an `IsPlayerControlled` check, idle-server NPC AI kept the mode flag pinned to "active" through the night, which invalidated the safety claim that idle-mode writers do zero UObject reads — when the `ExecuteInGameThread` queue starved past the 30 s threshold, the stale-guard fallback ran the writer directly on the async thread and raced UE GC, producing access violations inside `UE4SS.dll`. Three companion changes harden the same path: (1) the stale-guard fallback now drops the entry instead of executing the writer on the async thread, trading a delayed write for crash safety; (2) when `ExecuteInGameThread` itself throws at runtime, `_hasExecuteInGameThread` is now set to `false` so subsequent dispatches use the direct path immediately instead of re-throwing every tick; (3) the standalone-heartbeat `LoopAsync` call is nil-guarded for degraded UE4SS modes. Thanks to @Numa26210 for the diagnosis and patch set.

## [1.1.1] - 2026-04-27

### Added

- **Server Activity Log.** Windrose+ now writes a structured server-side activity record to `windrose_plus_data\logs\YYYY-MM-DD.log` (line-delimited JSON, append-only, daily roll). Captures `mod.boot`, `config.load` / `config.load.fail`, `player.join`, `player.leave`, `admin.command` (with caller, args, status, and duration), and a 5-minute `heartbeat` snapshotting active multipliers, mode, and player count. Each entry carries a per-boot `sid` (session id) so a single restart cycle can be isolated. Mods can append their own entries with `WindrosePlus.API.logEvent(name, payload)`.

### Removed

- **`windrose_plus_data\events.log`** is no longer written. Player join/leave records that previously landed there are now part of the Server Activity Log under `windrose_plus_data\logs\YYYY-MM-DD.log`. External tooling that tailed the old single-file path needs to point at the new dated files instead.

## [1.1.0] - 2026-04-26

### Changed

- **Renamed the `craft_cost` multiplier to `craft_efficiency` ([#40](https://github.com/HumanGenome/WindrosePlus/issues/40)).** The implementation has always interpreted higher values as cheaper recipes (`2.0` halves ingredient counts, `0.5` doubles them) — same convention as `xp`, `loot`, and `crop_speed` where higher means a better outcome for the player. Older docs described the same setting as cost scaling, which led readers to set `0.5` expecting half cost and instead getting double cost. The rename closes that gap. The legacy key `craft_cost` is still accepted with identical semantics, so existing configs keep working without edits.

  ```
  Old key (still works)     New key (recommended)        Effect
  craft_cost = 2.0          craft_efficiency = 2.0       Recipes cost half (more efficient)
  craft_cost = 0.5          craft_efficiency = 0.5       Recipes cost double (less efficient)
  ```

### Fixed

- **PAK builder no longer hard-fails when a CurveTable row pattern doesn't match a row in the live game pak ([#39](https://github.com/HumanGenome/WindrosePlus/issues/39)).** When Windrose ships a game update that renames a row name, every admin with an `.ini` override targeting that row had their server unable to start. The builder now emits a warning, drops the unmatched pattern, and continues with the rest of the table. If every override for a table is unmatched, the table is skipped entirely. Thanks to ismenc for the diagnostic output that pinpointed `HealthModifier` in `CT_Mob_StatCorrection_CoopBased` as the renamed row.

### Documentation

- Added `xp` to the cross-server portability warning in the README ([#16](https://github.com/HumanGenome/WindrosePlus/issues/16)). Characters levelled with non-default `xp` may fail to join other servers running stock multipliers, in the same client-authoritative bucket as `stack_size`. Keep `xp = 1` if you expect cross-server portability.

## [1.0.21] - 2026-04-26

### Fixed

- **Idle servers no longer crash with `STATUS_FATAL_USER_CALLBACK_EXCEPTION` after ~9 minutes ([#36](https://github.com/HumanGenome/WindrosePlus/issues/36)).** `dispatchTick` scheduled writers via `pcall(ExecuteInGameThread, function() ... end)`, which resolves the `ExecuteInGameThread` global *before* entering the protected boundary. When the global was transiently nil (UE4SS init/shutdown windows, or any path that left the dispatcher unresolved), `pcall` itself threw and the error escaped into UE4SS' callback dispatcher, which terminated the host process. The schedule call is now wrapped inside the `pcall`'s protected function, so a nil global becomes a trappable Lua error and the writer falls through to the existing direct-execution fallback. Thanks to @manuelVo for the diagnosis and patch.

## [1.0.20] - 2026-04-25

### Fixed

- **Sea-chart no longer turns blood-red when tiles are missing.** The Leaflet `errorTileUrl` literal in the dashboard decoded to `rgba(255, 0, 0, 127)` — a 50%-opacity red pixel — instead of the transparent placeholder the surrounding code assumed. Whenever a zoom level had no rendered tiles (e.g. only zoom 6 exists on disk and the viewport requests zoom 1), Leaflet stretched the 1×1 red pixel across every empty tile slot and the map area went solid crimson. Replaced with a verified transparent 1×1 PNG so missing tiles fall through to the `#seachart-map` background instead of painting the panel red.

## [1.0.19] - 2026-04-25

### Changed

- **Character repair is now an inline modal under the player list.** The standalone `/repair` page has been removed. The repair entry point is a small "Repair character save" link beneath the player list on the main dashboard; clicking it pops a modal styled to match the rest of the UI (Cinzel/Cormorant fonts, gold-on-dark palette, dashed upload area). The repair flow itself is unchanged — same `/api/character-repair` POST, same 200 MB cap, same safe-mode-only behavior, same downloaded `windrose-save-repaired.zip`.

## [1.0.18] - 2026-04-25

### Fixed

- **Status writer no longer stalls on idle dedicated servers.** With zero players online, the game thread ticks very slowly. The `dispatchTick` coalescer queued each writer (`Query.writeIfDue`, `LiveMap.writeIfDue`, `POIScan.writeIfDue`, mod ticks) onto the game thread via `ExecuteInGameThread`, then refused to queue another until the previous one drained. On idle servers the queue would sit undrained for minutes, all subsequent ticks would skip, and `server_status.json` (plus the dashboard's WP version line) would freeze at whatever the last successful drain wrote. The dispatcher now treats a 30-second-old pending entry as a starved queue, force-clears it, and runs the writer directly on the async thread — safe in idle mode because the writers do effectively zero UObject reads when no players are online.

## [1.0.17] - 2026-04-25

### Added

- **`wp.jump` and `wp.gravity` admin commands.** Per-player JumpZVelocity and GravityScale multipliers, same UX as `wp.speed` (range 0.1–20 / 0–10 respectively, supports player names with spaces). Thanks to @dnirchi for the contribution ([#27](https://github.com/HumanGenome/WindrosePlus/pull/27)).

### Fixed

- **Movement cheats now survive death/respawn.** `wp.speed`, `wp.jump`, and `wp.gravity` previously lost their effect when the pawn was destroyed and respawned with blueprint defaults. A self-terminating 2 s ticker re-applies any active multiplier on pawn-identity change (the only signal that's a real respawn rather than a transient sprint/crouch state shift). The ticker stops itself when no multipliers are active and consumes zero CPU when idle.
- **`harvest_yield` multiplier now applies to mineral nodes ([#29](https://github.com/HumanGenome/WindrosePlus/issues/29)).** Copper, iron, and other mineral foliage are loot-table-driven (`LootTables/Foliage/DA_LT_Mineral_*.json`), which the previous `ResourcesSpawners/`-only filter missed. Berries, wood, and other gatherable spawners were unaffected. The harvest pass now also walks mineral loot tables using the same Min/Max schema as the loot pass; if both `loot` and `harvest_yield` are non-default, the multipliers stack on minerals (e.g. `loot=2, harvest_yield=2` → 4× mineral yield).
- **`wp.version` and dashboard now report the correct version.** The Lua `WindrosePlus.VERSION` constant and the PowerShell `$Version` banner literal both shipped at `"1.0.14"` in v1.0.15 and v1.0.16, so live `wp.version` output and the dashboard's WP-version line both lied. Both literals are now stamped from the git tag at release time by a new release-pipeline step that hard-fails if either substitution misses, so a future refactor renaming the constant is caught at release time instead of shipping a mis-stamped zip. Thanks to @t04glovern for the contribution ([#30](https://github.com/HumanGenome/WindrosePlus/pull/30)).

## [1.0.16] - 2026-04-24

### Fixed

- **Removed disk I/O and UObject walks from the per-player movement hook.** `ServerSaveMoveInput` no longer drives `Query.forceWrite`, `LiveMap.writeIfDue`, or `POIScan.writeIfDue` directly. Those writers ran on the game thread once per second whenever any player was moving, performing `FindAllOf("PlayerController")` / `FindAllOf("Pawn")` / `FindAllOf("R5MineralNode")` walks plus 4 disk operations per write — visible as tick-time hitches on populated servers. The hook now only flips active-mode state; the existing 2 s `LoopAsync` loop drives writes.
- **Inverted Query idle cadence.** `Query._idleInterval` was 2 s while the active interval was 5 s, so empty servers wrote `server_status.json` and re-read `ServerDescription.json` 2.5x more often than populated ones. Idle interval is now 30 s; active stays at 5 s.
- **Dispatched UObject reads to the game thread.** `Query.writeIfDue`, `LiveMap.writeIfDue`, and `POIScan.writeIfDue` are now scheduled via UE4SS `ExecuteInGameThread` from the async loop, with per-writer coalescing so a backed-up game thread cannot queue duplicate work. Previously these ran directly on UE4SS' async thread and could race the game thread's iteration of `FindAllOf` results — most races silently returned nil under `pcall`, but races against in-flight GC could crash the server.
- **POIScan no longer retries a failed scan every tick.** Added an in-flight guard so the game-thread and async-thread paths cannot run the scan simultaneously, plus a 60 s backoff after any failed scan. Previously a single failed `json.encode` or `io.open` would re-run the full `FindAllOf("Actor")` walk on every subsequent tick (game thread 1 Hz + async loop 0.5 Hz) until a successful scan landed. Manual trigger files still bypass the refresh-interval gate but no longer bypass the backoff, so a stuck trigger cannot spam scans.
- **POIScan write integrity.** `_scanAndWrite` now checks return values from `f:close`, `os.rename`, and the trigger-file `os.remove`, so a silent write failure can't mark the scan as succeeded and a stuck trigger file is logged instead of looping.
- **Idle-transition force-write actually runs now.** `WindrosePlus.updatePlayerCount` referenced an undefined `Query` global (the local `Query` declaration appears later in the file), so the active→idle transition write was a silent no-op since the function was added. Now resolved through `WindrosePlus._modules.Query` at call time, so 0-player dashboards reflect the empty state within ~2 s of the last player leaving instead of waiting for the next idle write.

## [1.0.15] - 2026-04-24

### Removed

- **Idle CPU Limiter is gone.** The bundled `IdleCpuLimiter` C++ mod, the out-of-process `WindrosePlusLimiterAgent.ps1` release agent, and the `performance.idle_cpu_limiter_enabled` / `performance.idle_cpu_limit_percent` config keys have all been removed. The Windows Job Object CPU-rate cap could not be made safe against Windrose's boot/handshake burst: any cap low enough to meaningfully reduce idle CPU was also low enough to time out connecting players, and lifting the cap via in-process sentinel polling or a parallel TCP-watcher agent did not close the race reliably on loaded hosts. Idle Windrose servers will once again use normal CPU; plan capacity accordingly. `install.ps1` now actively removes any leftover `IdleCpuLimiter` UE4SS mod directory, `idle_cpu_limiter_*` sentinel files under `windrose_plus_data\`, and any `IdleCpuLimiter` entry in `mods.txt` from prior versions. Existing `windrose_plus.json` files that still contain a `performance` block are ignored safely.

## [1.0.14] - 2026-04-23

### Added

- **Out-of-process Idle CPU Limiter release agent (`tools/WindrosePlusLimiterAgent.ps1`).** Watches inbound TCP connections on the game port and toggles the DLL's disable sentinel so the cap is lifted before a connecting client times out. The agent runs at normal priority outside the capped job, eliminating the race where the DLL's in-process release checks are themselves throttled to the idle rate. Opt-in: launch manually alongside the server or wire into your own start script.

### Changed

- **Disabled `stack_size`, `weight`, and `inventory_size` multiplier PAK patching.** Crash reports tied these three multipliers to the same `R5BLBusinessRule.h:374` "Inventory.Module.Default" validator signature as the previously-disabled `points_per_level` path. Even the narrow `MaxCountInSlot > 1` guard for stack_size (issue #3) did not prevent the engine's inventory-module validator from rejecting the resulting state at runtime. The multipliers remain accepted in config for forward compatibility but are no-ops in the PAK builder until a validator-aware patch path exists AND a character-save sanitizer can safely undo saved inflated state. Safe multipliers that still function: `loot`, `xp`, `craft_cost`, `crop_speed`, `cooking_speed`, `harvest_yield`.

### Fixed

- **Added dashboard Character Repair for known progression drift ([#24](https://github.com/HumanGenome/WindrosePlus/issues/24)).** The authenticated dashboard now has a `/repair` page that accepts a zipped local `SaveProfiles` folder, runs a bundled fail-closed repair tool, and returns `windrose-save-repaired.zip`. Safe mode only fixes the known no-spend `RewardLevel < CurrentLevel` drift and refuses spent-point or unknown save shapes instead of hand-editing BSON.
- **Stopped presenting `wp.givestats` / `points_per_level` as working point grants ([#18](https://github.com/HumanGenome/WindrosePlus/issues/18)).** `wp.givestats` now says exactly what it does: records an audit note only. `points_per_level` is documented and kept as a disabled/no-op compatibility key because its PAK path can corrupt progression saves.
- **Prevented high-risk inventory multiplier builds from combining with conflicting PAK mods ([#25](https://github.com/HumanGenome/WindrosePlus/issues/25)).** When `inventory_size`, `stack_size`, or `weight` is non-default, the PAK builder now scans installed third-party PAKs before writing `WindrosePlus_Multipliers_P.pak`. If another PAK also contains inventory assets, the build stops with a restore-from-backup warning and removes any existing generated multiplier PAK so a stale high-risk override cannot load. Advanced admins can set `WINDROSEPLUS_ALLOW_PAK_CONFLICTS=1` after testing the exact PAK combination.
- **Made dashboard RCON timeouts diagnosable instead of generic ([#13](https://github.com/HumanGenome/WindrosePlus/issues/13)).** The Lua command worker now writes a heartbeat, recovers a stale `pending_commands.processing` batch after restart, and records command-worker errors. The dashboard writes command files atomically and reports whether the worker is missing, stale, failed to consume a command, or consumed it without returning a response.
- **Fixed Sea Chart tile generation on Linux/Docker installs ([#21](https://github.com/HumanGenome/WindrosePlus/issues/21)).** The map export path now includes the normal installed `windrose_plus\tools\generateTiles.ps1` location, the dashboard records `map_generation_status.json`, and tile rendering no longer depends on `System.Drawing`, which is not reliable under Linux PowerShell. PNG tiles are written by a bundled cross-platform renderer instead.
- **Fixed CurveTable extraction missing the global ScriptObjects container ([#22](https://github.com/HumanGenome/WindrosePlus/issues/22)).** The builder now invokes `retoc to-legacy` against the full `R5\Content\Paks` directory instead of only `pakchunk0-WindowsServer.utoc`, so retoc can see companion containers such as `global.utoc` when converting CurveTable assets.

## [1.0.13] - 2026-04-23

### Fixed

- **Added dashboard Bind IP support ([#26](https://github.com/HumanGenome/WindrosePlus/issues/26)).** Multi-IP hosts can now pass `-BindIp` to `start_dashboard.bat` or set `server.bind_ip` in `windrose_plus.json`.
- **Fixed type-specific INI rebuild detection ([#15](https://github.com/HumanGenome/WindrosePlus/issues/15)).** `windrose_plus.food.ini`, `windrose_plus.weapons.ini`, `windrose_plus.gear.ini`, and `windrose_plus.entities.ini` are now honored even when no root `windrose_plus.ini` exists.
- **Made empty CurveTable extraction caches fail loudly ([#22](https://github.com/HumanGenome/WindrosePlus/issues/22)).** Failed or incompatible `retoc` extraction no longer degrades into "No CurveTable changes needed"; the builder clears empty caches, retries extraction, and surfaces the retoc output.

### Changed

- **Documented save-safety and full-disable recovery steps ([#25](https://github.com/HumanGenome/WindrosePlus/issues/25)).** README and config reference now warn about inventory-affecting PAK edits, conflicting PAK mods, and how to fully disable Windrose+ for recovery testing.
- **Added Windrose Server Manager to integrations ([#8](https://github.com/HumanGenome/WindrosePlus/issues/8)).**

## [1.0.12] - 2026-04-23

### Changed

- **Moved Idle CPU Limiter opt-in to `windrose_plus.json`.** Self-hosted admins can now set `performance.idle_cpu_limiter_enabled` and `performance.idle_cpu_limit_percent` instead of creating marker files by hand. The installer still honors the old marker files for compatibility.
- **Documented CPU limiter setup for normal server owners.** README and config reference now show the exact JSON block to enable or disable the limiter and explain when to raise the idle CPU percent.

## [1.0.11] - 2026-04-23

### Fixed

- **Avoided accidental idle CPU limiter re-enables on upgrade.** Self-hosted installs now require either `windrose_plus_data\idle_cpu_limiter_enabled` or a custom `idle_cpu_limiter_cpu_rate.txt` before the installer enables the limiter. Fresh and upgraded installs remain disabled unless the server owner opts in.
- **Made multiplier PAK no-op handling explicit.** `points_per_level` is ignored when deciding whether a multiplier PAK is expected, stale multiplier PAKs are removed when there are no active PAK-backed multipliers, and active non-default multipliers now fail loudly if no files were modified.
- **Reloaded RCON config before password checks.** Dashboard/RCON password changes now apply on the next command instead of requiring a server restart.

### Changed

- Release packaging now fetches the bundled C++ mod DLLs from a pinned release tag and verifies SHA-256 hashes before building the public ZIP.

## [1.0.10] - 2026-04-23

### Fixed

- **Made the idle CPU limiter boot and rejoin safe ([#23](https://github.com/HumanGenome/WindrosePlus/issues/23)).** The opt-in limiter now waits for real Windrose server readiness (`Login finished successfully` plus `Initialized as an R5P2P listen server`) and for fresh post-boot `server_status.json` writes before applying the idle CPU cap. It also watches the dedicated-server log for early P2P/ICE connection activity and lifts the cap immediately when a player starts connecting, instead of waiting for `player_count` to flip. On the tested Windows dedicated host this preserved ~`2%` idle CPU with no join/login kick on capped idle rejoin.

## [1.0.9] - 2026-04-23

### Fixed

- **Made the idle CPU limiter opt-in after slow-load/time-out reports ([#23](https://github.com/HumanGenome/WindrosePlus/issues/23)).** The limiter used Windrose+'s `player_count` status to decide when the server was idle, but Windrose can still report zero players while someone is connecting, loading a character, or finishing the tutorial. That meant the server could stay under the low idle CPU cap during the join path and time out before the player became visible. Installs and upgrades now create `windrose_plus_data\idle_cpu_limiter_disabled` by default unless the host already has a custom `idle_cpu_limiter_cpu_rate.txt`, and hosts can opt in by deleting the disabled marker.

### Changed

- **Documented manual limiter controls.** `windrose_plus_data\idle_cpu_limiter_disabled` disables the limiter, and `windrose_plus_data\idle_cpu_limiter_cpu_rate.txt` can raise or lower the cap for hosts that explicitly opt in.

## [1.0.8] - 2026-04-23

### Fixed

- **`points_per_level` multiplier disabled — character-corruption crash ([#20](https://github.com/HumanGenome/WindrosePlus/issues/20), [#4](https://github.com/HumanGenome/WindrosePlus/issues/4)).** Patching `TalentPointsReward` / `StatPointsReward` / `PointsReward` / `SkillPoints` / `AttributePoints` in `DA_HeroLevels.json` caused the engine's `R5BLPlayer_ValidateData` rule to fail `RewardLevel < CurrentLevel`, crashing the server with `R5GameProblems.cpp:211` the moment the affected character tried to join. Isolated to a single-file PAK with `pts=3` alone on a virgin world — still crashes. `MultiplierPakBuilder.ps1` now skips the `points_per_level` patch path entirely; config still accepts the key for compatibility but applies no modifications.
- **Surface AV-quarantine as the cause when `repak.exe` / `retoc.exe` are missing ([#19](https://github.com/HumanGenome/WindrosePlus/issues/19)).** `WindrosePlus-BuildPak.ps1` now detects a missing binary under `tools\bin\` and explicitly calls out Windows Defender / third-party AV quarantine as the most likely cause, with allowlist instructions.
- **Idle Windrose servers no longer burn full CPU cores while waiting for players.** Replaced the old affinity-based idle optimizer with a C++ `IdleCpuLimiter` UE4SS mod that applies a Windows Job Object CPU hard cap only while the server is confirmed idle. The default idle cap is 2% total CPU, the cap is lifted automatically when players are present, the process keeps its full CPU affinity mask, and the limiter fails open if player status is missing or stale.
- **Removed the Lua affinity signal path.** Windrose+ no longer writes affinity request files or changes process affinity when servers enter idle/active mode.
- **Fixed idle status recursion.** The zero-player transition no longer re-enters the status writer repeatedly, and idle status checks now stay frequent enough to lift the CPU cap quickly when activity appears.

### Added

- **Bundled `IdleCpuLimiter.dll` in releases and the installer.** Fresh installs and upgrades now place it under `ue4ss\Mods\IdleCpuLimiter\dlls\main.dll` and enable it in `mods.txt`.

### Known Issues

- **`stack_size` multiplier has no in-game effect ([#17](https://github.com/HumanGenome/WindrosePlus/issues/17)).** Server-side PAK patching of `InventoryItemGppData.MaxCountInSlot` is overridden by client-side caps; the knob requires a matching client mod to take effect. The setting is still accepted in config for server operators who distribute a matching client PAK, but it will not change stack caps for vanilla clients.

## [1.0.7] - 2026-04-19

### Fixed

- **`MultiplierPakBuilder.ps1` crash on large `GrowthDuration` values ([#7](https://github.com/HumanGenome/WindrosePlus/issues/7)).** The crop-speed patcher cast the divided duration to `[int]` (Int32, max ~2.1 billion). Windrose stores some growth durations in game-time units that exceed that ceiling — the one reported hit 21 billion — so the cast threw `InvalidCastIConvertible` and aborted the build. Same fix applied to `Exp` (levels with huge XP requirements) and `CookingProcessDuration` so long production timers can't trip the same ceiling. All three now use `[long]` (Int64).
- **`wp.speed` refused to match players whose name contains a space ([#5](https://github.com/HumanGenome/WindrosePlus/issues/5)).** Handler assumed `args[1]` was the whole name and `args[2]` was the multiplier, so RCON whitespace-tokenizing "John Smith 1.5" into three args left `args[2] = "Smith"` which `tonumber` rejected. Now peels the multiplier off the trailing arg and joins everything before it as the name — same pattern already used by `wp.givestats`.
- **`wp.speed 1.0` did not visibly restore normal speed until server restart ([#5](https://github.com/HumanGenome/WindrosePlus/issues/5)).** `CheatMovementSpeedModifer` isn't replicated — setting it server-side updated server prediction but the client kept running at the old speed. Handler now caches each pawn's original `MaxWalkSpeed` on first touch and writes `MaxWalkSpeed = base * mult` alongside the cheat modifier, so `wp.speed <player> 1.0` takes effect immediately.

## [1.0.6] - 2026-04-18

### Fixed

- **Stale version / invite code in `/status` after a Windrose game patch.** The query module loaded `R5\ServerDescription.json` once at server boot and cached the parsed values in memory, so when Windrose stamped a new `DeploymentId` into that file after a game update the HTTP endpoint kept reporting the old version until the dedicated server was restarted a second time. `_collectAndWrite` now re-reads the file every cycle, so `version`, `invite_code`, `name`, `password_protected`, and `max_players` reflect whatever is currently on disk within one status tick (5s active, 30s idle). The read is guarded by the existing `pcall(json.decode, …)`, so a mid-write race with the game leaves the previous cached values intact for that cycle.

## [1.0.5] - 2026-04-18

### Added

- **New `harvest_yield` multiplier.** Scales `Amount.Min`/`Amount.Max` on every entry inside `ResourcesSpawners/` JSON assets, so harvesting a resource node (berries, ore, wood, herbs, etc.) drops more (or fewer) items per interaction. Independent of `loot` (chest/enemy drops) and `crop_speed` (farm growth time). Range `0.1`–`100.0`, defaults to `1.0`. Surfaces in `wp.config`, `wp.status`, `server_status.json`, and the dashboard. Min stays at `1` after rounding so a low multiplier can't zero out a node.

### Notes

Issue [#4](https://github.com/HumanGenome/WindrosePlus/issues/4) (per-level stat rewards skipped when XP gain crosses multiple levels) remains open. The required engine-level catchup hook on `R5HeroLevelUpComponent` is still risky to register inside Windrose's UE4SS host (other RegisterHook attempts have crashed the server in earlier dev passes), so the fix stays deferred. `wp.givestats` (added in 1.0.4) records compensation notes to `windrose_plus_data/stat_grants_queue.log` for audit only.

## [1.0.4] - 2026-04-18

### Added

- **`wp.givestats <player> <stat_count> [talent_count]` admin command.** Records stat/talent point compensation notes to a per-server queue file (`windrose_plus_data/stat_grants_queue.log`) so server owners can audit who needs compensation for [#4](https://github.com/HumanGenome/WindrosePlus/issues/4) — characters that level up multiple times in a single XP gain only fire one stat-point reward, even though they cleared several levels at once. This command is audit-only and does not change the character in-game. Range `1`–`100` per axis. Player names with spaces are supported.
- **Append-only `windrose_plus_data/events.log`.** Line-delimited JSON records every player join and leave so external server-management tools can `tail -F` the file without polling the HTTP API or scraping the dashboard. Each entry has `ts`, `type`, `player`, and best-effort `x`/`y`/`z` (coordinates are populated only when the join/leave poller resolved a pawn position — they may be missing for very fast disconnects). Events derive from the same poll-based detector that powers the in-game player list, so a transient query miss can produce a spurious leave/rejoin pair; consumers should treat sub-second flips as noise. Existing in-process `WindrosePlus.API.onPlayerJoin` / `onPlayerLeave` callbacks are unchanged — this is an additive file-based channel for tools that don't run inside Lua.

### Notes

Issue [#4](https://github.com/HumanGenome/WindrosePlus/issues/4) (per-level stat rewards skipped when XP gain crosses multiple levels) is a base-game level-up event firing once per XP packet. The fix needs an in-game catchup hook on `R5HeroLevelUpComponent` to walk the levels gained and award the missed `StatPointsReward` / `TalentPointsReward` values one at a time. Until that lands, `wp.givestats` is only an audit trail for manual follow-up.

## [1.0.3] - 2026-04-18

### Fixed

- **`loot` multiplier was duplicating equipment drops ([#3](https://github.com/HumanGenome/WindrosePlus/issues/3)).** The PAK builder scaled every entry in every loot table, including weapons, armor, jewelry, and other one-of-a-kind gear. With `loot = 4`, a chest that should drop 1 sword dropped 4. The patcher now skips entries whose `LootItem` path lives under `InventoryItems/Equipments/` so only stackable resources scale.
- **`stack_size` multiplier was making explicitly-unstackable items stackable ([#3](https://github.com/HumanGenome/WindrosePlus/issues/3)).** The previous check (`MaxCountInSlot > 0`) treated `1` as "stack of one, scale it." Items the game intends to be unique — gear, jewelry, ship cannons, lore notes — were turning into stackable inventory. The check is now `> 1`, so original stack=1 items stay unstackable.

### Added

- **New `cooking_speed` multiplier.** Divides `CookingProcessDuration` on every Recipe in the PAK, which speeds up alchemy elixirs, fermentation, smelting, and any other timed production. Value is a multiplier just like `crop_speed` (`2.0` = half the time). Range `0.1`–`100.0`. Defaults to `1.0`. Surfaces in `wp.config`, `wp.status`, `server_status.json`, and the dashboard.

### Changed

- PAK builder now reads back temp-dir JSON via explicit BOM-less UTF-8 instead of `Get-Content -Raw`. Prevents Windows PowerShell 5.1 from mis-decoding files that an earlier multiplier already wrote, which would have caused `cooking_speed` and `points_per_level` to corrupt prior `craft_cost` / `xp` edits in mixed-shell setups.
- PAK builder clamps every multiplier input to a minimum of `0.01` defensively so passing `0` or a negative value can't divide-by-zero or collapse durations to garbage. Lua already clamps; this hardens the standalone `WindrosePlus-BuildPak.ps1` entry path.
- Dropped a dead `"Character"` filter in the `inventory_size` patcher. It scanned 877 files and matched zero — confirmed against the live game PAK. Net effect: faster builds, no behavior change.

## [1.0.2] - 2026-04-18

### Fixed

- **"Encoding errors" on Windows PowerShell 5.1** (the shell still shipped by default on Windows and on Nitrado hosts). Several bundled scripts and installer output contained em-dash characters in UTF-8 files without a byte-order-mark. Without a BOM, Windows PowerShell falls back to the legacy ANSI codepage and mangles those bytes into parse or display errors — the symptom some users worked around by manually swapping `powershell` for `pwsh` in their launchers. All bundled `.ps1` files now ship with a UTF-8 BOM so both `powershell` (5.1) and `pwsh` (7+) parse them correctly.
- **JSON output from the PAK builder had a BOM on 5.1 but not on 7.** `Set-Content -Encoding UTF8` means "with BOM" on Windows PowerShell and "no BOM" on PowerShell 7 — a long-standing platform gotcha that made PAK contents subtly differ between shells. All JSON writes now emit BOM-less UTF-8 regardless of which shell runs them.

### Changed

- `StartWindrosePlusServer.bat` and `server/start_windrose_plus.bat` prefer PowerShell 7 (`pwsh`) when it's on PATH and fall back to Windows PowerShell 5.1 (`powershell`) otherwise. Both work correctly after the encoding fix above; the preference just picks the newer shell when available.

## [1.0.1] - 2026-04-17

### Fixed

- **Multipliers not applying to the game ([#2](https://github.com/HumanGenome/WindrosePlus/issues/2)).** Editing `windrose_plus.json` updated `wp.config` / `wp.status` but gameplay stayed at defaults because the override PAK the game loads at startup was never being rebuilt. Multiplier edits (and `.ini` edits) now need the rebuild step before launch — `StartWindrosePlusServer.bat` at the server root handles it automatically, or you can call `tools/WindrosePlus-BuildPak.ps1 -ServerDir "<gameDir>"` from your own launcher. Hash cache makes the no-change case a ~millisecond no-op.
- PAK builder now applies `inventory_size` and `points_per_level` multipliers in addition to the existing six. Both were parsed from config previously but never patched into the game files.

### Added

- `tools/bin/repak.exe` and `tools/bin/retoc.exe` are bundled in the release zip. No internet access or manual tool install required for the PAK rebuild step.
- Dashboard shows a "config changed — restart to apply" banner when it detects a stale PAK.
- `GET /api/pak-status` endpoint reports PAK freshness for tooling.
- Build-input hash cache (`R5\Content\Paks\.windroseplus_build.hash`) lets repeat launches of the wrapper exit in a fraction of a second when nothing has changed. Bumps to the bundled tools, the game pak, or the WindrosePlus version all invalidate it automatically.

### Changed

- Dashboard re-reads `windrose_plus.json` on every auth attempt instead of caching it at startup, so RCON password changes take effect without restarting the dashboard. Includes a short retry loop for transient read races.
- `[Multipliers]` in `windrose_plus.ini` now emits a warning and is ignored. Put multipliers in `windrose_plus.json` so the in-game `wp.config` stays honest about what's actually applied.
- `WindrosePlus-BuildPak.ps1` now fails loud with non-zero exit on any error and will not delete an existing override PAK unless invoked with the explicit `-RemoveStalePak` flag.

## [1.0.0] - 2026-04-15

Initial public release.

### What's included

- **7 active multipliers** — loot, XP, stack size, craft cost, crop speed, weight, inventory size
- **2,400+ INI settings** — player stats, talents, weapons, food, gear, creatures, co-op scaling
- **30 admin commands** — server monitoring, player info, entity counts, diagnostics, config management
- **Web dashboard** — password-protected console with autocomplete and Sea Chart live map
- **Live map** — real-time player and mob positions, auto-generated terrain tiles
- **CPU optimization** — idle servers use fewer cores, full restore on player connect
- **Lua mod API** — custom commands, player events, tick callbacks, hot-reload
- **Automated installer** — auto-detects game folder, downloads UE4SS, preserves configs on update

[1.0.14]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.14
[1.0.13]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.13
[1.0.12]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.12
[1.0.11]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.11
[1.0.10]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.10
[1.0.9]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.9
[1.0.8]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.8
[1.0.7]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.7
[1.0.4]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.4
[1.0.3]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.3
[1.0.2]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.2
[1.0.1]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.1
[1.0.0]: https://github.com/HumanGenome/WindrosePlus/releases/tag/v1.0.0
