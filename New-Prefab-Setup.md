# Setting up your prefab

## 1. ⚠ Limits:
* Must adhere to all GV server rules
* [Click here to view the MOTD for rules](https://docs.google.com/document/d/1TrG3qAe3n7IOfJm_Y9TmF7fQv1TaUOOPz8BLv6KWSrc/edit?usp=sharing)
* No Gravity Drives (incompatible with RivalAI)
* Minimal subgrids (except DDS)
* Spaceships only (for now)
* Original designs only that YOU own

## 2. All prefabs must contain the following:
|Block|Name|Settings|
|-----|----|----|
|Antenna|NPC Antenna|Range: 15000m, Enable Broadcasting ✅, Show ship name 🟥, HUD Text *BLANK*|
|Remote Control|NPC Remote Control|
|Beacon|NPC Beacon| Toggle block `Off`|

## 3. Thrust/Gyro/Power systems
* Protect the Remote control so the ship isn't disabled quickly
* Provide sufficient power output for all thrusters and systems
* Enough gyro power so its not too sluggish, but not too twitchy
* Sufficient and balanced thrust in all directions
* Enough H2 tanks to fly for 30 mins if H2 thruster based

## 4. Weapons
* Turrets
* Fixed weapons
* Gatling pod subgrids
* Protect vulnerable areas with interior turrets expecially around the Remote Control

## 5. DDS Setup (if applicable)
* RivalAI is compatible with DDS Turrets and Missiles, but not Torpedos (due to manual fire)
* DDS and Missile PBs must be loaded with the latest versions and enabled
* Rotor-turret rotors must be enabled and rotor lock off
* Missile welders must be enabled
* First missile salvo should be pre-printed
* Missile projectors must enabled, with projection loaded, and Keep projection ✅
* Components for printing additional missiles must be pre-loaded
* Only include enough components for a few missile salvos and no more

### 6. [Optional] Warheads:
* Max 8 warheads for self-destruct on RAI RC compromised (only recommended for large ships)

## 7. Disable the following:
* All Beacons
* Extra Antennas
* Laser Antennas
* Screens/LCDs
* Programmable blocks (except DDS)
* Jump Drives
* Warheads
* Medical Rooms
* Survival Kits
* Projectors (and consoles)

## 8. [Optional] Remove/Replace the following:
* Large Reactors
* Jump Drives
* ~~Addtional Controllers (if to be used in Wave Spawner)~~

*RAI target profiles now accept target filtering by RivalAI RC blocks*

## 9. Fill tanks and charge batteries
* MES and RAI are not able to change these states

## 10. Empty all extra inventory
* MES and RAI will fill Uranium and ammunition according to their behaviors.
* Remember to keep sufficient components for DDS missiles
* Loot cargo must be approved Mordith/FPC

## 11. Name the grid
* Name grid with name to be used in `<Prefab SubtypeId="GVE-NPC ship name">`
* Use `GVE-NPC` prefix for main mod NPCs
* Example name: `GVE-NPC Donnager` or `RVR-NPC Trans-U`

## 12. TEST propulsion in relevant environment
* In survival
* In atmosphere and gravity if applicable
* If using DDS, test all turrets and missiles

## 13. Make sure ships are not static/station
* MES and RAI have a hard time making static grids a ship

## 14. Take a blueprint
* Congrats, your ship is set up
* Continue to Submitting your prefab section below

## 15. [Optional] Author prefab export:
* Singleplayer Offline
* F11 menu
* Export clipboard to file
* Do not send prefab files by themselves to Mike Dude, as they are difficult to paste into SE to examine

# Submitting your prefab

## GV Player submissions:
1. Upload to workshop (preferred)
2. [Click this link to submit your blueprint](https://github.com/Blaylock1988/GVE-GuardiansVsEnvironment/issues/new?assignees=Blaylock1988&labels=New%2C+Prefab&template=player-blueprint-submission-form.md&title=Blueprint+Submission%3A+)
3. Alternatively, attach a zip with your blueprint to the request form

*[Meridius MES NPC Setup guidelines here for reference](https://gist.github.com/MeridiusIX/eeeec6ad92291a359db8e2e440fa2d3a#npc-grid-setup-guidelines-for-modular-encounters-spawner)*

