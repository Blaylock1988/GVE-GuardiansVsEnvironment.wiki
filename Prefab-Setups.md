### 1. All prefabs must contain the following:
|Block|Name|Settings|
|-----|----|----|
|Antenna|NPC Antenna|Range: 15000m, Enable Broadcasting ✅, Show ship name 🟥|
|Remote Control|NPC Remote Control|
|Beacon|NPC Beacon| Toggle block `Off`|

If a prefab is to be used with Wave Spawner it must only have 1 Remote Control, and no other controllers including cockpits, seats, control stations etc. This will ensure that the wave spawner logic considers the block defeated when its NPC Remote Control has been compromised.

### Disable:
* All Beacons
* Extra Antennas
* Laser Antennas
* Screens/LCDs
* Programmable blocks (except DDS)
* Jump Drives
* Warheads
* Medical Rooms
* Survival Kits

### Remove/Replace:
* Large Reactors
* Jump Drives

### Empty all inventory except for loot
MES and RAI will fill Uranium and ammunition.



Follow Guidelines found on Meridius's GIST NPC Setup: https://gist.github.com/MeridiusIX/eeeec6ad92291a359db8e2e440fa2d3a#npc-grid-setup-guidelines-for-modular-encounters-spawner