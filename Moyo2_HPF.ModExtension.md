Adds extra fields to WorkGiverDefs and JobGiverDefs. Used by CompResourceHarvestable to work.

## WorkGiverDef fields
* **harvestJobDef**: The JobDef this WorkGiver will give out.

## JobDef fields
* **isSelf**: Enables the pawn to harvest themselves.
* **totalWork**: Work needed, in ticks, to harvest a pawn.
* **xpPerTick**: XP given to the activeSkill per tick of totalWork.
* **activeSkill**: The skill to take into account when harvesting.
* **activeStat**: The stat to take into account when harvesting.