<p align="center">
  <img src="assets/readme/crimson-raven.png" alt="Substance — Crimson Raven" width="100%">
</p>

<h1 align="center">Substance for Schedule I</h1>

<p align="center">
  A keyboard-controlled in-game menu and Windows Hub for Schedule I.<br>
  <strong>v2.3.0</strong> &nbsp;·&nbsp; Windows x64 &nbsp;·&nbsp; Steam build <code>27661134</code>
</p>

<p align="center">
  <strong><a href="https://github.com/SkxOpticz/substance-s1/releases/latest/download/SubstanceHub.exe">Download Substance Hub for Windows</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/SkxOpticz/substance-s1/releases/latest">Latest release</a>
  &nbsp; · &nbsp; <a href="changelog.md">Changelog</a>
  &nbsp; · &nbsp; <a href="https://discord.gg/QckJmXcDfv">Discord</a>
</p>

**Substance** (formerly SoloDesk) puts player settings, inventory, travel, world controls and more in one menu. Use the Hub to install the plugin, launch the game, check for updates and manage backups. Once your save loads, press <kbd>Insert</kbd> to open the menu.

**New in 2.3.0** — Keep one launcher for future updates. The Hub verifies each release, downloads the plugin and backs up the current version. Automatic plugin updates are optional.

[Install](#installation) · [Controls](#controls) · [Features](#menu-guide) · [Co-op](#private-co-op) · [Banners](#custom-banners) · [Updates](#updates-and-removal) · [Help](#troubleshooting)

## Installation

You need **Windows x64**, **.NET Framework 4.8** and the Steam **IL2CPP** build of Schedule I listed above. The Hub can set up BepInEx 6 and the required Unity files during installation. Allow internet access for those downloads.

> [!IMPORTANT]
> Back up your saves before installing. The Windows EXE has no Authenticode signature. The Hub checks its own signed release manifest for subsequent downloads. Keep security protections enabled and check the download before running it.

1. Close Schedule I. From [the v2.3.0 release](https://github.com/SkxOpticz/substance-s1/releases/tag/v2.3.0), download **`SubstanceHub.exe`** under **Assets**. The EXE includes the plugin. You do not need to install the DLL or manifest files separately.
2. Keep the EXE in a writable folder outside the game. If you have a 2.2.x installer, switch to this launcher once. Open it to launch **Substance Hub**. Check the game folder, or use **Browse** to select `Schedule I.exe` beside `Schedule I_Data`.
3. Choose **Install** for a new installation or **Update** for a recognized older version. Confirm the destination and wait for the Hub to finish.
4. Choose **Start game** or launch from Steam. The first launch can take a few minutes. Look for **Substance injected** at the title menu.
5. Load a save, wait for your character to appear, turn on Num Lock and press <kbd>Insert</kbd>.

**Try it first** — Open **Tools → Show frame rate**. Choose **Hide frame rate** to turn it off. This lets you test the menu without changing your balance or inventory.

<details>
<summary><strong>Verify the v2.3.0 download with SHA-256</strong></summary>

Download [SHA256SUMS.txt](https://github.com/SkxOpticz/substance-s1/releases/download/v2.3.0/SHA256SUMS.txt) from the same release. Open PowerShell in the folder containing the EXE and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\SubstanceHub.exe'
```

The v2.3.0 executable should match this value, ignoring letter case.

```text
9cdd9c1b65a72f879e43d2faf1f6227dee3f4f4d1afd4cb3bf9acff309e2846e
```

If it differs, stop and download the file again from the release page. A match confirms that your copy matches the published file. It does not establish that the program is safe.

</details>

## Controls

![Home, Player and Recovery menus showing the twelve categories, toggle switches and value selectors](assets/readme/menu.png)

*Menu preview rendered from the v2.2.0 interface tests. Green switches are on, gray switches are off, and the white row marks your selection.*

| Action | Key |
| --- | --- |
| Open or hide the menu after loading a save | <kbd>Insert</kbd> |
| Move up or down | <kbd>Num 8</kbd> / <kbd>Num 2</kbd> or ↑ / ↓ |
| Open a submenu or go back | <kbd>Num 6</kbd> / <kbd>Num 4</kbd> or → / ← |
| Select, toggle or confirm | <kbd>Num 5</kbd> or <kbd>Enter</kbd> |
| Cycle through Home, Active and Banners | <kbd>Num 7</kbd> / <kbd>Num 9</kbd> |
| Jump through long lists | <kbd>Page Up</kbd> / <kbd>Page Down</kbd> |
| Refresh Online Players, Banners or the Hub | <kbd>F5</kbd> |
| Acknowledge the private co-op warning | <kbd>Ctrl</kbd> + <kbd>F6</kbd> |
| Relock co-op and clear active effects with the panel open | <kbd>F7</kbd> |

**Typing a custom value** — Select **Custom amount** or **Custom quantity**. Both sets of number keys now type digits. Use <kbd>Backspace</kbd> to erase one digit, <kbd>Delete</kbd> to clear the field, <kbd>Enter</kbd> to apply or <kbd>Esc</kbd> to cancel.

**Before you confirm** — The game keeps running while the panel is open. **Save now**, **Clear trash** and **Remove from session** require a second confirmation within four seconds. In the weapon picker, confirming a replacement with a full hotbar can replace the entire held stack.

## Menu guide

| Category | What you can do |
| --- | --- |
| **Player** | Toggle God mode, refill health or stamina, adjust speed, jump and gravity, manage wanted level and police behavior, grant XP or enable Sleight of Hand. |
| **Recovery** | Add or remove pocket cash and bank funds, reset the ATM allowance, adjust casino wagers and sliders, preview Ride the Bus or enable Always jackpot. |
| **Inventory** | Edit the held stack, expand stack limits, change quality and packaging, grow plants, spawn vehicles and toggle unlimited spray paint. |
| **Teleport** | Choose a named destination from the current game world. |
| **Items** | Browse the game’s item catalog by category and add an item to your hotbar. |
| **World** | Change the clock, weather, day length and time scale, or trigger thunder and lightning. |
| **Tools** | Show or hide the frame rate, clear trash or save the world. |
| **Weapons** | Browse the weapon picker and toggle Rapid fire, Infinite ammo and No reload independently. |
| **Clients** | Manage NPC customers and prospects, adjust friendship and set individual sample chances. |
| **Online Players** | As the private co-op host, inspect guests, teleport to a guest or remove them from the session. |
| **Active Effects** | Review enabled switches and custom wagers. Turn off effects without hunting through each category. |
| **Banners** | Preview the eight included designs or choose a custom PNG. |

<details>
<summary><strong>Common tasks and examples</strong></summary>

- **Restore health.** God mode blocks incoming damage. Select **Player → Health → 100** to heal damage you already took.
- **Change a stack to exactly 50.** Hold an unlocked non-cash item, then choose **Inventory → Held quantity → Custom quantity**. Type `50` and press Enter. This sets the final total. Use **Items** to add a new item instead.
- **Subtract $1,379 from the bank.** Choose **Recovery → Remove bank funds → Custom amount**, enter `1379` and confirm. The selected action determines whether the balance increases or decreases.
- **Reset a wager.** Enter `0` on the corresponding bet row. **Reset casino** clears all three custom wagers and the casino switches together.
- **Choose ammo behavior.** Infinite ammo supplies spare rounds. No reload refills an empty gun automatically and uses compatible spares unless Infinite ammo is also on. Rapid fire changes firing speed separately.

</details>

## Private co-op

> [!WARNING]
> Live Steam multiplayer remains untested. Players may see different balances, items or results. Crashes, save corruption and account penalties are possible. Use only in a private session with the host’s permission. Have the host back up their save first.

Open the menu after spawning. Read the warning and press <kbd>Ctrl</kbd> + <kbd>F6</kbd> only after the host agrees. This acknowledges permission locally. It does not send the host a request. Check the footer for **GUEST** or **CO-OP HOST**.

![Simulated guest warning and host view of a fictional guest named Rowan](assets/readme/co-op.png)

*Simulated co-op views. The guest sees the permission prompt. The host can see health, status and synchronized inventory slots.*

- **Hosts** can open **Home → Online Players** below **Clients**. Select a guest with <kbd>Num 6</kbd>. The list refreshes automatically or with <kbd>F5</kbd>. Inventory is read-only. **Teleport to player** moves you beside the guest. **Remove from session** disconnects them without banning them.
- **Guests** cannot open Online Players, save the world manually, spawn police vehicles, adjust sample odds, preview Ride the Bus or enable Always jackpot. The host may overwrite local changes.
- **Leaving a session** clears approval. You can also press <kbd>F7</kbd> with the panel open. Hiding it with <kbd>Insert</kbd> leaves active switches running. Completed transactions and saved changes can persist.

## Custom banners

![Eight Substance banner designs including Crimson Raven, Ice Diamond, Banknote, Nightshade, Gold Vault, Torn Bills, Viper and Blood Rose](assets/readme/banners.png)

After the first launch, choose **Banners** in the Hub to open `BepInEx\config\Substance\Banners` inside the game folder.

1. Copy a PNG into that folder. Use **1600 × 288 pixels** for an exact fit. Other aspect ratios are cropped from the center.
2. In the game, open **Banners** and press <kbd>F5</kbd>.
3. Preview with <kbd>Num 8</kbd> / <kbd>Num 2</kbd>. Apply with <kbd>Num 5</kbd> or cancel with <kbd>Num 4</kbd>.

Your selection survives restarts. If you upgraded from SoloDesk, copy any personal PNGs into the new folder using unique filenames.

## Updates and removal

<p align="center">
  <img src="assets/readme/hub.png" width="746" alt="Substance Hub with the Update button and optional automatic plugin updates">
</p>

*The Hub and plugin have separate version numbers. Click the latest version for the release summary.*

**Installed** shows the plugin in your game folder. **Hub version** identifies the launcher. **Latest on GitHub** comes from the signed release manifest. The Hub checks at startup and when you press **F5**. If the network is unavailable, you can still launch an installed game.

| Goal | What to do |
| --- | --- |
| Update Substance | Close Schedule I and choose **Update**. Confirm the release summary. Only the plugin is downloaded when the Hub is current. |
| Update the Hub | Choose **Update Hub** to verify and restart the new launcher. Keep opening your original EXE. If the game still needs an update, choose **Update** after the restart. |
| Enable automatic plugin updates | Check **Auto-update plugin** for this game folder. It runs when the Hub checks with the game closed. Undoing an update or removing the plugin disables it. |
| Check a rejected download | Press **F5** to retry. The Hub refuses an invalid signature, unexpected file hash or older release metadata. |
| Roll back an update | Choose **Undo update** when a matching plugin backup exists. Your current saves stay in place. |
| Remove Substance | **Remove Substance** permanently deletes the plugin, settings, custom banners and all Substance and SoloDesk backups, including save copies and archived mods. Current saves, shared loader files and other installed plugins stay in place. |
| Clean up an old uninstall | Choose **Clean leftovers** to delete remaining settings and backups. |
| Restore the original loader | Use **Backups → Restore original loader** before removal. It archives the current loader and may disable other mods. |

**Substance stays installed after a PC restart.** You can close the Hub and launch from Steam. Keep the EXE for maintenance.

<details>
<summary><strong>Find backups or recover a save</strong></summary>

If you need an old save or loader, open **Backups** before removal. Copy anything you want to keep outside the game folder. Removal permanently deletes both Substance-Backups and SoloDesk-Backups.

Plugin rollback and removal leave saved game progress intact. To recover an earlier save, close the game and back up the current saves first. Locate the matching account and slot in the snapshot’s `Saves` folder. Restore only that slot under

```text
%USERPROFILE%\AppData\LocalLow\TVGS\Schedule I\Saves
```

Replacing a slot discards newer progress in it. Check Steam Cloud synchronization before resuming.

</details>

## Troubleshooting

| Problem | First thing to check |
| --- | --- |
| The Hub cannot find the game | Choose **Browse**, select the correct `Schedule I.exe` and press **Refresh**. |
| The Hub reports a changed build or an unrecognized plugin | Click the status message for details. Check the supported Steam build and keep your backups before changing any files. |
| Insert does nothing | Wait for a save to load and focus the game window. Check `BepInEx\LogOutput.log` for Substance startup messages or compatibility warnings. |
| The keypad does not navigate | Turn on Num Lock or use the arrows and Enter. While typing an amount, press Esc to return to navigation. |
| Online Players says **Host only** | The roster unlocks for a verified private co-op host after confirmation. Use **Clients** for NPCs. |
| The Hub shows the wrong repository | Select **GitHub**, enter `SkxOpticz/substance-s1` and choose **Save & check**. Local maintenance also works offline. |
| An item will not fit | Free a compatible hotbar slot or choose a smaller amount. Use **Recovery** for cash. |

## Support

<p align="center">
  <img src="assets/readme/raven.png" width="72" alt="Substance raven emblem"><br>
  <strong><a href="https://discord.gg/QckJmXcDfv">Join the support Discord</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/SkxOpticz/substance-s1/issues/new">Report a bug</a>
  &nbsp; · &nbsp; <a href="https://github.com/SkxOpticz/substance-s1/releases">All releases</a>
</p>

When reporting a problem, include the Substance version, Steam build, session type (solo, host or guest), the steps that triggered it and what you expected to happen. Share only the relevant log lines and remove personal details.

Substance is an unofficial Schedule I mod. It is independent of TVGS.
