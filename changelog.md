## Community & Support

- **[Official Discord Server](https://discord.gg/QckJmXcDfv)**
- **[Download the Latest Release](https://github.com/SkxOpticz/substance-s1/releases/latest)**
- **[Report a Bug](https://github.com/SkxOpticz/substance-s1/issues)**
- **[View All Releases](https://github.com/SkxOpticz/substance-s1/releases)**

> [!IMPORTANT]
> Substance is intended for single-player and private multiplayer sessions with the host's permission. Always back up your save files before using modifications.

---

# Substance

## v2.3.0 — One launcher for future updates

### Substance Hub 1.0.0

- Download **SubstanceHub.exe** once. Keep opening the same file after future Hub updates.
- See the installed plugin, Hub version and latest published plugin separately. Click the latest version for release notes.
- Choose **Update** to download the plugin directly. Choose **Update Hub** when a launcher upgrade is available. The new Hub must pass a startup check before it becomes the preferred version.
- Turn on **Auto-update plugin** to update an existing installation when the Hub checks with Schedule I closed. It starts off and turns off after rollback or removal.
- The Hub checks the release signature and SHA-256 download hashes. It keeps the previous plugin for **Undo update**. Installed games still launch offline.

### Upgrading from 2.2.x

Download the new launcher once and use **Update**. Your existing game folder, saves and plugin settings stay in place. The Windows EXE itself has no Authenticode signature.

---

## v2.2.1 — Permanent removal

- **Remove Substance** now deletes the recognized plugins, settings, custom banners and all Substance and SoloDesk backups in the selected game folder. This includes copies of saves and archived mods. Deletion bypasses the Recycle Bin.
- **Clean leftovers** clears files from older uninstalls even when the plugin is already gone.
- **Backups → Restore original loader** is now separate. Use it before permanent removal if you need the old loader.
- The Hub checks for locked files and linked folders before deletion, then checks for remaining files. Other installed mods and active game saves stay in place.
- Verified upgrade from v2.2.0, rollback, reinstall and removal in isolated copies of the game directory.

---

## v2.2.0 — Online Player Management & GitHub Integration

**Status:** Released

### Added
- Added a dedicated **Online Players** category.
- Added host-only multiplayer management functionality.
- Added a dynamically refreshing list of connected players.
- Added individual player management submenus.
- Added the ability to view connected players' health and current status.
- Added read-only inspection of synchronized player inventories.
- Added teleportation to connected players.
- Added the ability for hosts to remove players from their session.
- Added a secondary confirmation before removing a player.
- Added manual player list refreshing using `F5`.
- Added GitHub Releases integration directly into Substance Hub.
- Added a dedicated GitHub repository configuration button.
- Added automatic online version checking when opening Substance Hub.
- Added a **View Release** button when a newer release is available.

### Changed
- Expanded the main menu to accommodate 12 categories.
- Separated installed, bundled, and latest available versions inside the Hub.
- Improved handling of long game installation paths.
- Updated the application icon to the official Substance raven logo.
- Improved multiplayer permission validation.
- Improved player identification when multiple players have identical names.

### Fixed
- Fixed unwanted colored boxes appearing around rounded Hub buttons.
- Fixed graphical artifacts around button corners.
- Fixed inconsistent button hover and disabled states.
- Fixed certain button labels being cut off.
- Added safeguards against performing actions on disconnected or replaced players.

### Multiplayer Restrictions
- Online Players is restricted to verified session hosts.
- Guests cannot access player management functionality.
- Multiplayer permissions are revoked when the host or session changes.
- Online player management is disabled during single-player sessions.

> [!WARNING]
> Live Steam multiplayer testing is still pending. Multiplayer functionality should be considered experimental.

---

## v2.1.1 — Substance Hub Preview

**Status:** Preview Build

### Added
- Added separate version displays for installed, bundled, and online releases.
- Added preliminary online release checking functionality.
- Added the official Substance application icon.

### Changed
- Improved the overall appearance of Substance Hub.
- Improved game directory readability.
- Improved button sizing and alignment.
- Improved version status indicators.
- Improved visual feedback when updates are available.

### Fixed
- Fixed several graphical inconsistencies throughout the Hub.
- Fixed text clipping on certain buttons.
- Fixed incorrect alignment of version information.

### Developer Notes
- This was an experimental preview build.
- The preliminary release checking system was replaced with GitHub integration in v2.2.0.
- No additional gameplay modifications were introduced in this version.

---

## v2.1.0 — Substance Hub

### Added
- Introduced **Substance Hub**, a dedicated Windows application for managing Substance.
- Added automatic Schedule I installation detection.
- Added Steam library detection.
- Added manual game directory selection.
- Added persistent game directory preferences.
- Added a **Start Game** button.
- Added installed version detection.
- Added local update detection.
- Added one-click installation and updating.
- Added an **Undo Update** feature.
- Added a dedicated **Remove Substance** option.
- Added original game loader restoration.
- Added direct access to the game installation directory.
- Added direct access to the banners directory.
- Added direct access to installation backups.
- Added a refresh button and `F5` refresh support.
- Added installation status and error notifications.
- Added detection of whether Schedule I is currently running.

### Changed
- Replaced the previous numbered console installer with a graphical Windows application.
- Introduced a dark-themed interface featuring Substance branding.
- Improved installation and update confirmation prompts.
- Improved compatibility checks before installation.
- Improved recognition of previous SoloDesk and Substance installations.
- Improved backup handling during installation and updates.
- Improved installation error reporting.

### Fixed
- Fixed several issues involving previous installation detection.
- Improved handling of missing game files.
- Improved handling of incompatible game versions.
- Prevented installation changes while Schedule I is running.
- Added safeguards against replacing unrecognized plugin files.

### Installation Information
- Substance remains installed after restarting your PC.
- Substance Hub does not need to remain open while playing.
- Removing Substance through the standard removal option preserves other installed plugins.
- Restoring the original loader is a separate operation that may affect other installed modifications.

---

## v2.0.2 — Gameplay Expansion & Menu Overhaul

### Added
- Added **God Mode**.
- Added **Rapid Fire**.
- Added a startup notification displaying `Substance injected`.
- Added rounded iOS-style toggle switches.
- Added green indicators for enabled features.
- Added gray indicators for disabled features.
- Added improved selected-option highlighting.
- Added additional submenu navigation indicators.

### God Mode
- Prevents incoming damage to the local player while enabled.
- Can be enabled and disabled during gameplay.
- Restores normal damage handling when disabled.
- Appears in the Active Effects menu while enabled.

### Rapid Fire
- Reduces weapon firing delays.
- Reduces weapon cocking delays.
- Automatically applies to newly equipped compatible weapons.
- Restores original weapon timings when disabled.
- Functions independently of Infinite Ammo and No Reload.

### Menu Reorganization

#### Player
Previously known as Player Options.

- God Mode
- Health
- Stamina
- Movement Speed
- Jump Force
- Gravity
- Clear Wanted Level
- Reduce Wanted Level
- Increase Wanted Level
- Law Enforcement Intensity
- Police Ignore Player
- Experience
- Sleight of Hand

#### Recovery
Previously known as Wallet & ATM.

- Add Pocket Cash
- Remove Pocket Cash
- Add Bank Funds
- Remove Bank Funds
- Reset ATM Limit
- Automatic ATM Limit Reset
- Ride the Bus Preview
- Always Jackpot
- Remove Casino Betting Limits
- Custom Ride the Bus Bets
- Custom Blackjack Bets
- Custom Slot Machine Bets
- Reset Casino Settings

#### Inventory
Previously known as Gear.

- Held Item Quantity
- Remove Stack Limits
- Item Quality
- Item Packaging
- Grow Plants
- Spawn Vehicles
- Unlimited Spray Paint

#### Teleport
Previously known as Travel.

- Teleportation to available in-game destinations.
- Improved destination selection.

### Changed
- Merged Law Enforcement options into Player.
- Merged Casino options into Recovery.
- Reordered the main menu for easier navigation.
- Improved menu descriptions and contextual information.
- Improved Active Effects functionality.
- Increased visible rows in Player and Recovery.
- Improved toggle appearance and readability.

### Fixed
- Fixed several menu alignment issues.
- Improved handling of active effects when leaving a session.
- Improved weapon timing restoration.
- Improved menu startup behavior.
- Prevented the menu from opening before the startup notification has appeared and a game world has loaded.

---

## v2.0.1 — Inventory & Installation Hotfix

### Fixed
- Fixed incorrect "Inventory Full" notifications.
- Fixed inventory capacity calculations when Remove Stack Limits was enabled.
- Fixed issues preventing items from being added to otherwise available inventory slots.
- Fixed stack quantity calculations exceeding supported limits.
- Improved installer cleanup and removal handling.

### Changed
- Increased expanded item stack capacity to 1,000,000.
- Preserved existing item stacks exceeding the expanded limit.
- Improved item quantity validation.
- Improved inventory space detection.
- Improved feedback when adding items.
- Added verification that requested items were successfully received.

### Testing
- Tested all 245 non-cash items available in the supported game build.
- Tested empty, partially occupied, and full inventories.
- Tested installation upgrades and rollback functionality.

---

## v2.0.0 — The Substance Rebrand

### Added
- Officially introduced **Substance**, formerly known as SoloDesk.
- Added eight custom menu banners.
- Added a redesigned installation experience.
- Added migration support for previous SoloDesk installations.
- Added Substance-specific configuration and backup handling.

### Included Banners
- Crimson Raven — Default
- Banknote
- Blood Rose
- Gold Vault
- Ice Diamond
- Nightshade
- Torn Bills
- Viper

### Changed
- Completed the transition from SoloDesk to Substance.
- Rebranded the in-game menu.
- Rebranded the installer.
- Rebranded configuration directories.
- Rebranded plugin and logging information.
- Replaced `SoloDesk.dll` with `Substance.dll`.
- Updated the default menu artwork.
- Improved custom banner management.
- Standardized bundled banners to a resolution of 1600 × 288.

### Compatibility
- Added recognition of previous SoloDesk releases.
- Preserved support for previous installation backups.
- Retained existing gameplay functionality and menu controls.

---

# SoloDesk — Legacy Releases

## v1.4.2 — Rebranding & Interface Improvements

### Added
- Added additional submenu functionality.
- Expanded toggle-based feature controls.
- Began the transition from SoloDesk to Substance.

### Changed
- Improved toggle handling.
- Improved submenu organization.
- Improved consistency between menu categories.
- Began replacing legacy SoloDesk branding.
- Prepared the project for the Substance v2.0.0 release.

---

## v1.4.0 — Inventory, Weapons & Stability Improvements

### Added

#### Inventory & Items
- Expanded the item catalog.
- Added 13 organized item categories.
- Added custom held-item quantities.
- Added Remove Stack Limits.
- Added additional packaging options.
- Added Brick packaging.
- Added Unlimited Spray Paint.

#### Vehicles
- Expanded vehicle spawning functionality.
- Added support for nine available vehicles.
- Added host restrictions for police vehicle spawning.

#### Weapons
- Added a dedicated Weapons category.
- Added a weapon selection submenu.
- Added support for seven selectable weapons.
- Added Infinite Ammo.
- Added No Reload.
- Added confirmation before replacing occupied inventory slots.

#### Clients
- Added a dedicated Clients category.
- Added individual customer and prospect management.
- Added alphabetical client selection.
- Added friendship level modification.
- Added individual sample acceptance modification.
- Added individual sample preference modification.

### Changed
- Improved inventory management.
- Improved item category navigation.
- Improved weapon selection handling.
- Improved multiplayer restrictions.
- Introduced a separate Windows setup executable.

### Fixed
- Addressed various bugs and stability issues.
- Improved handling of invalid inventory selections.
- Improved validation of held items before modification.
- Improved handling of unavailable menu options.

---

## v1.3.0 — Menu Redesign & Navigation

### Added
- Added a redesigned in-game graphical interface.
- Added dedicated submenus.
- Added toggle-based feature controls.
- Added the **Active Effects** menu.
- Added the **Banners** menu.
- Added custom PNG banner support.
- Added live banner previews.
- Added persistent banner selection.
- Added a custom numerical input system.
- Added player health and financial information to the menu footer.
- Added contextual option descriptions.
- Added visible menu position indicators.

### Changed
- Changed the default menu activation key from `F8` to `Insert`.
- Introduced numeric keypad navigation.
- Improved keyboard navigation.
- Improved submenu transitions.
- Improved handling of custom numerical values.
- Reduced unnecessary confirmation prompts.
- Improved the visibility of enabled features.

### Banner Options
- Classic
- Banknote
- Custom PNG images

### Controls

| Key | Function |
| --- | --- |
| Insert | Open or close the menu |
| Numpad 8 | Navigate up |
| Numpad 2 | Navigate down |
| Numpad 6 | Enter submenu |
| Numpad 4 | Go back |
| Numpad 5 | Select or toggle |
| Numpad 7 | Previous tab |
| Numpad 9 | Next tab |
| F5 | Refresh available banners |

---

## v1.2.0 — In-Game Interface & Multiplayer Support

### Added
- Introduced private Steam co-op support.
- Added multiplayer host detection.
- Added multiplayer guest detection.
- Added multiplayer permission confirmation.
- Added session-specific authorization.
- Added automatic permission revocation when changing sessions.
- Added multiplayer warning notifications.
- Added host and guest status indicators.
- Added restrictions for host-dependent functionality.

### Changed
- Continued the transition away from console-based interaction.
- Expanded the in-game graphical interface.
- Improved session detection.
- Improved multiplayer compatibility checks.
- Improved handling of loading screens and disconnections.
- Improved validation before executing gameplay modifications.

### Multiplayer Controls

| Key | Function |
| --- | --- |
| Ctrl + F6 | Acknowledge private multiplayer permission |
| F7 | Revoke multiplayer access and disable active effects |
| F8 | Open or close the menu in this legacy version |

### Restrictions
- Recognized public sessions are blocked.
- Multiplayer functionality requires acknowledgment each session.
- Certain functionality is restricted to the host.
- Permissions automatically expire when the session changes.

---

## v1.1.0 — Financial & Casino Expansion

### Added

#### Wallet & Banking
- Added custom pocket cash amounts.
- Added custom bank account amounts.
- Added custom money removal amounts.
- Added weekly ATM deposit limit resetting.
- Added automatic ATM limit resetting.
- Added ATM usage information.

#### Casino
- Added a dedicated Casino category.
- Added Ride the Bus card preview.
- Added Always Jackpot.
- Added expanded casino betting limits.
- Added custom Blackjack bets.
- Added custom Ride the Bus bets.
- Added custom Slot Machine bets.
- Added a Reset Casino option.

#### Player
- Added Sleight of Hand.
- Improved pickpocketing functionality.

### Changed
- Improved custom numerical input.
- Improved financial modification handling.
- Improved casino wager validation.
- Added additional safeguards for large financial transactions.

---

## v1.0.0 — Initial Release

The original release of **SoloDesk**, introducing the foundation of what would eventually become Substance.

### Added
- Initial keyboard-controlled modification menu.
- Eight original menu categories.
- Support for 30 distinct gameplay commands.
- Player health and financial information.
- Command confirmation system.
- Automatic save backups.
- Game version compatibility checks.
- Installation and restoration utilities.

### Original Features

#### Player
- Health modification.
- Stamina modification.
- Movement speed modification.
- Jump force modification.
- Gravity modification.
- Experience modification.

#### Wallet
- Add pocket cash.
- Remove pocket cash.
- Add bank funds.
- Remove bank funds.

#### Items
- Browse registered game items.
- Add selected items to inventory.
- Select item quantities.

#### Gear
- Modify item stack sizes.
- Modify item quality.
- Modify item packaging.
- Grow plants.
- Spawn vehicles.

#### Travel
- Teleport to available in-game locations.

#### World
- Change the time of day.
- Change weather conditions.
- Modify game speed.
- Modify day duration.
- Trigger thunder.
- Trigger lightning.

#### Law Enforcement
- Clear wanted level.
- Reduce wanted level.
- Increase wanted level.
- Modify police intensity.
- Toggle police attention.

#### Tools
- Display FPS.
- Hide FPS.
- Clear trash.
- Save the current game.

### Original Limitations
- Single-player support only.
- No multiplayer functionality.
- No custom banner support.
- No dedicated graphical installation hub.
- Limited preset values.
- Keyboard-only navigation using the original control scheme.

---

# Current Menu Categories

| Category | Description |
| --- | --- |
| Player | Health, movement, experience and law enforcement |
| Recovery | Cash, banking, ATM and casino modifications |
| Inventory | Item quantities, quality, packaging and vehicles |
| Teleport | Travel between available locations |
| Items | Browse and obtain registered game items |
| World | Time, weather and environmental modifications |
| Tools | General utilities and game management |
| Weapons | Weapon selection and firing modifications |
| Clients | NPC customer relationships and sample management |
| Online Players | Host-only multiplayer management |
| Active Effects | View and manage enabled modifications |
| Banners | Customize the appearance of the menu |

---

# Current Controls

| Key | Function |
| --- | --- |
| Insert | Open or close Substance |
| Numpad 8 | Navigate up |
| Numpad 2 | Navigate down |
| Numpad 6 | Enter a submenu |
| Numpad 4 | Return or exit |
| Numpad 5 | Select, confirm or toggle |
| Numpad 7 | Previous tab |
| Numpad 9 | Next tab |
| Page Up | Previous page |
| Page Down | Next page |
| F5 | Refresh supported menus |
| Ctrl + F6 | Acknowledge private multiplayer permission |
| F7 | Revoke multiplayer access |
| Enter | Confirm numerical input |
| Backspace | Remove a digit |
| Delete | Clear numerical input |
| Escape | Cancel input or return |

> [!TIP]
> Ensure Num Lock is enabled when using the numeric keypad.

---

# Compatibility

| Requirement | Supported |
| --- | --- |
| Operating System | Windows x64 |
| Game | Schedule I |
| Platform | Steam |
| Supported Steam Build | 27661134 |
| Mod Loader | BepInEx 6 IL2CPP |
| Single-player | Supported |
| Private multiplayer | Experimental |
| Public multiplayer | Unsupported |

---

# Known Issues

- Multiplayer functionality may produce synchronization issues.
- Certain modifications may be overwritten by the multiplayer host.
- Game updates may temporarily break compatibility.
- Some features require an active save and a fully loaded player.
- Live multiplayer testing has not been completed.
- The installation executable is currently unsigned.

---

# Disclaimer

Substance is an unofficial, independent modification for Schedule I.

Substance is not affiliated with, endorsed by, or associated with TVGS.

Use Substance responsibly and only in environments where you have permission to do so. The developers are not responsible for damaged save files, multiplayer synchronization issues, account penalties, or other unintended consequences resulting from its use.

Always maintain a backup of your save files before installing or updating Substance.

---

**[Discord](https://discord.gg/QckJmXcDfv)** • **[Latest Release](https://github.com/SkxOpticz/substance-s1/releases/latest)** • **[Report an Issue](https://github.com/SkxOpticz/substance-s1/issues)**

*Substance — Formerly SoloDesk.*
