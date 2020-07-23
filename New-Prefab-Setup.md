### 1. ⚠ Limits:
* Must adhere to all GV server rules
* No Gravity Drives (incompatible with RivalAI)
* Minimal subgrids (except DDS)
* Spaceships only (for now)

### 2. All prefabs must contain the following:
|Block|Name|Settings|
|-----|----|----|
|Antenna|NPC Antenna|Range: 15000m, Enable Broadcasting ✅, Show ship name 🟥|
|Remote Control|NPC Remote Control|
|Beacon|NPC Beacon| Toggle block `Off`|

### 3. DDS Setup (if applicable)
* RivalAI is compatible with DDS Turrets and Missiles, but not Torpedos (due to manual fire)
* DDS and Missile PBs must be loaded with the latest versions and enabled
* Rotor-turret rotors must be enabled and rotor lock off
* Missile welders must be enabled
* First missile salvo should be pre-printed
* Missile projectors must enabled, with projection loaded, and Keep projection ✅
* Components for printing additional missiles must be pre-loaded
* Only include enough components for a few missile salvos and no more

### 4. [Optional] Warheads:
* Max 8 warheads for self-destruct on RAI RC compromised (only recommended for large ships)

### 5. Disable the following:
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

### 6. [Optional] Remove/Replace the following:
* Large Reactors
* Jump Drives
* ~~Addtional Controllers (if to be used in Wave Spawner)~~

*RAI target profiles now accept target filtering by RivalAI RC blocks*

### 7. Fill tanks and charge batteries
* MES and RAI are not able to change these states

### 8. Empty all extra inventory
* MES and RAI will fill Uranium and ammunition according to their behaviors.
* Remember to keep sufficient components for DDS missiles
* Loot cargo must be approved Mordith/FPC

### 9. Name the grid
* Name grid with name to be used in `<Prefab SubtypeId="GVE-NPC ship name">`
* Use `GVE-NPC` prefix for main mod NPCs
* Example name: `GVE-NPC Donnager` or `RVR-NPC Trans-U`

### 10. Take Blueprint

### 11. TEST propulsion in relevant environment
* In survival
* In atmosphere and gravity if applicable
* If using DDS, test all turrets and missiles

### 11. Export in offline mode

*[Meridius MES NPC Setup guidelines here for reference](https://gist.github.com/MeridiusIX/eeeec6ad92291a359db8e2e440fa2d3a#npc-grid-setup-guidelines-for-modular-encounters-spawner)*

