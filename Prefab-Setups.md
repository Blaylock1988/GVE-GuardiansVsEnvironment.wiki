### 1. All prefabs must contain the following:
|Block|Name|Settings|
|-----|----|----|
|Antenna|NPC Antenna|Range: 15000m, Enable Broadcasting ✅, Show ship name 🟥|
|Remote Control|NPC Remote Control|
|Beacon|NPC Beacon| Toggle block `Off`|

### 2. Disable the following:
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

### 3. Remove/Replace the following:
* Large Reactors
* Jump Drives
* ~~Addtional Controllers (if to be used in Wave Spawner)~~

*If a prefab is to be used with Wave Spawner it must only have 1 Remote Control, and no other controllers including cockpits, seats, control stations etc. This will ensure that the wave spawner logic considers the block defeated when its NPC Remote Control has been compromised.*

### 4. Empty all inventory except for loot
* MES and RAI will fill Uranium and ammunition according to their behaviors.

### 5. Fill tanks and charge batteries
* MES and RAI are not able to change these states.

### 6. Name the grid
* Name grid with name to be used in `<Prefab SubtypeId="GVE-NPC ship name">`
* Use `GVE-NPC` for main mod NPCs

### 7. Take Blueprint

### 8. Export in offline mode

### 9. Check Meridius' guidelines
* [NPC Setup guidelines here](https://gist.github.com/MeridiusIX/eeeec6ad92291a359db8e2e440fa2d3a#npc-grid-setup-guidelines-for-modular-encounters-spawner)

