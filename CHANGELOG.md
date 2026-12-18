# 1.6.0 (2026-12-18)


### Features

* Bifrost has its own logo, the bridge gate (f60e88f)
* the Bifrost installer shows the bridge gate (d1f2021)

## 1.5.1 (2026-12-16)


### Bug Fixes

* read only the game modes that are open in Beta 2 (d976de7)

# 1.5.0 (2026-12-16)


### Features

* Quit and Check for updates in the tray menu (6fefbed)

# 1.4.0 (2026-12-16)


### Bug Fixes

* send only pantheon-level and temporary boosts, never a subscription's (fe85f0a)


### Features

* read Gauntlet saves, the Rift and active boosts (snapshot schema 8) (a4a37d0)

## 1.3.1 (2026-12-14)


### Bug Fixes

* follow the player when they switch accounts in the game (18313a5)

# 1.3.0 (2026-12-14)


### Features

* read fights, attempts, bounty hits, Tower of Strife, hero XP and skills, power and summons today (snapshot schema 7) (89ffa22)

# 1.2.0 (2026-12-14)


### Features

* read the player's Arena standing, defence and recent battles (snapshot schema 5) (7ef32ca)
* read the player's Pantheon boss attempts, claims, trial and pending rewards (snapshot schema 6) (8144395)

# 1.1.0 (2026-12-14)


### Features

* a build from source uploads to the local dev site, the installed release to the live site (a2140da)
* read imprints and the imprint on each weapon (snapshot schema 4) (a18fedd)

# 1.0.0 (2026-12-13)


### Bug Fixes

* back off failed uploads, keep the token on a 401, never open the browser unasked (d96a163)
* call them heroes, not gods, in the Bifrost window and messages (14490fe)
* end pairing on an already-used code; open the pair page only from the tray (21d146f)
* never upload a broken capture as good data; no heap scan every tick (5202a34)
* read every equipped armour slot of a champion (c3685f0)
* the Bifrost window shows the same rows as Raid Aegis's (177606a)


### Features

* Bifrost companion reads the player's champions, gear and pantheon from Godforge (read-only) (b0c312d)
* Bifrost window showing what the app is doing, like Raid Aegis (238cf3c)
* capture level progress, summon pity and account level (schema 2) (e9885c1)
* exe icon and version information (Bifrost for Godforge, TF Gaming) (3174286)
* https-only server address; say so when Bifrost is already running (8c4b317)
* pair with the Bifrost site and upload snapshots; one copy at a time (87d0d06)
* per-user Windows installer (no admin), start with Windows, keeps data on uninstall (be00ab8)
* read quests: progress missions, daily/weekly/monthly quests and login calendars (cb220e3)
* read the wallet: gold, rubies, energy and every other currency (68efb98)
* releases go to the public, source-free TF-Gaming/bifrost repo (0f2f180)
* system tray with status, pairing, log and start with Windows (0964394)
* verified auto-updater with an "Update available" tray item (dc99428)
