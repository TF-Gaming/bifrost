# Bifrost for Godforge

**The free desktop companion for [Bifrost](https://godforge.tf-gaming.com), the unofficial fan-made site for Godforge.**

Bifrost runs quietly in your system tray while you play, and its window shows what it is doing. It keeps your heroes, weapons, armour, jewels,
pantheon, level stars and best runs, summon pity, account level, realm reputation and your currencies and items (gold,
rubies, energy, spirits, alchemy stones, Godsteel and the rest), and your quests (progress missions, daily, weekly
and monthly quests, and login calendars such as Ryven's Chosen), your Arena standing (honour, rank, defence team
and recent battles), your Pantheon boss attempts (your best damage and team each day, and the rewards waiting for
you), your recent fights, attempts per stage, gold dungeon hits and Tower of Strife progress up to date on your
Bifrost account, so you don't have to type in your roster by hand.

Bifrost is unofficial and fan-made. It is not affiliated with or endorsed by Fateless Ltd or Godforge.

## Install

1. Download the latest installer from [Releases](https://github.com/TF-Gaming/bifrost/releases/latest), or from
   the [download page](https://godforge.tf-gaming.com/download).
2. Run `BifrostSetup-*.exe`. It installs for your Windows user only, into `%LOCALAPPDATA%\Programs\Bifrost`, and
   doesn't need administrator rights, so Windows won't ask you to approve it.
3. In the Bifrost window, click **Connect to my Bifrost account**. Your browser opens Bifrost: sign in and approve
   this PC. Your account needs a verified email address.

That's it. Start Godforge and your account fills in by itself.

The Bifrost window shows whether Godforge is running, whether you're connected, when your account was last updated,
and how many heroes, weapons, armour pieces and jewels it found. Untick **Live updates** to pause it. Closing the window
keeps Bifrost running in the system tray: click the tray icon to open it again. Right-click the tray icon to turn
**Start with Windows** on or off, or to quit. When Windows starts Bifrost, it stays in the tray, so it never pops up
over your game.

## Updating

Bifrost checks for new versions by itself. When one is out, the Bifrost window and the tray menu show
**Update available**: click it
and Bifrost downloads the installer, checks it against the release's `checksums.txt`, installs it and starts
again.

## Is this safe?

- Bifrost only **reads** your own game data. It never changes the game, never plays or clicks for you, and never
  touches the game's files.
- It never asks for your game login, and never reads your password, session or linked accounts.
- It sends your data only to your own Bifrost account, over HTTPS.
- It needs no administrator rights.

The [transparency page](https://godforge.tf-gaming.com/transparency) lists exactly what Bifrost reads and sends.

## Uninstall

Uninstall **Bifrost for Godforge** from Windows Settings > Apps. It asks whether to also delete your Bifrost
settings and saved data in `%LOCALAPPDATA%\Bifrost`.

## Requirements

- Windows 10 or 11, 64-bit
- Godforge for Windows

## Report a problem

Something not working, or wrong on your account? Please
[open an issue](https://github.com/TF-Gaming/bifrost/issues). Include your Bifrost version (on the installer
and in Windows Settings > Apps) and what happened. The log is `%LOCALAPPDATA%\Bifrost\bifrost.log`.

## Who makes Bifrost

Bifrost is made by TF Gaming Ltd, a company registered in England and Wales (company number 17519659). It is free,
unofficial and fan-made, and is not affiliated with or endorsed by Fateless Ltd or Godforge. Godforge and its
characters, names, art and lore belong to Fateless Ltd.
