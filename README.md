# Wally World

**Haul more. Worry less.** Wally World is a free Star Citizen helper for Windows and Mac: trade routes, mining, interdiction and better in-game text, under one roof.

## Download
Go to the **[latest release](https://github.com/Tac0B1rd/Porch/releases/latest)** and download:

| Computer | File |
|---|---|
| Windows | `Wally.World_<version>_x64-setup.exe` |
| Mac | `Wally.World_<version>_universal.dmg` |

Install it once and Wally World **updates itself** from here: a bar appears in the app when a new version is ready.

### The first time you open it
The installers aren't code-signed, so your computer will be cautious once:
- **Windows** may show "Windows protected your PC". Choose **More info → Run anyway**.
- **Mac** may say it can't check the app for malicious software. Open **System Settings → Privacy & Security**, scroll down and choose **Open Anyway**.

Each release lists SHA256 checksums in `SHA256SUMS.txt` if you want to check your download. On Windows: `Get-FileHash .\<file>` in PowerShell.

## What's inside
- **Trade routes:** the best cargo runs for your ship and budget, one way or round trip, from live player-reported UEX Corp prices.
- **Mining (rock breaker):** type in your scan, pick who's mining (Prospector, MOLE, Golem, ROC), and see whether your crew can crack the rock and at what throttle.
- **Interdiction (snare planner):** pick where a target is heading and where they might come from. Wally World finds the spot that catches every route, or tells you it can't be done. Stanton for now.
- **Game text:** one-click install of MrKraken's **StarStrings** (Windows), which adds missing info to in-game text such as blueprint rewards on contracts. Kept up to date every patch, and fully removable.
- **Your look:** light, dark (Night shift), Trash Can and Phosphor themes, plus spacing and text size.

More departments are on the way: item locator, sell finder, refinery, ship builder, weapons, CCU chains, missions and blueprints.

## Credits
- Prices, terminals, ships and mining equipment: [UEX Corp](https://uexcorp.space/), reported by the community.
- Quantum drop-out distances: [Star Citizen Wiki](https://starcitizen.tools/).
- Stanton positions: [Valalol's Star-Citizen-Navigation](https://github.com/Valalol/Star-Citizen-Navigation) (MIT License).
- [StarStrings](https://github.com/MrKraken/StarStrings) is MrKraken's work. Wally World downloads it from his GitHub and doesn't change it.
- The rock breaker is inspired by [PeaceFrog's Rock Breaker](https://rockbreaker.peacefroggaming.com/) and the snare planner by [Dolus's SnarePlan](https://snareplan.dolus.eu/).

## Fine print
Wally World is a free fan tool. It isn't affiliated with any real store, with Roberts Space Industries or with Cloud Imperium Games. Star Citizen® is a registered trademark of Cloud Imperium Rights LLC. Prices are player-reported, so check the terminal before you buy.

This repository only holds release files. Updates are signed, and installed copies accept only updates signed for Wally World.
