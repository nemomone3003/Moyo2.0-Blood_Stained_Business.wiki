Documentation for the XML side of our custom code. Meant for nemonian to know how to use stuff without needing to go through my source.

<details>
<summary>Namespace</summary>

### Namespace
Moyo2 is our namespace. For every XML field we want to add, we need to prefix it with `Moyo2.`. For example: `Moyo2.MoyoCompProperties`.

You probably know this already but it's not bad to have this incase you get derpy. I definitely forget about it sometimes
</details>

<details>
<summary>AltitudeLayer</summary>

### AltitudeLayer 
All of the AltitudeLayers in the game, top of the list is the lowest one:

```
{
    Terrain,
    TerrainScatter,
    Floor,
    Conduits,
    FloorCoverings,
    FloorEmplacement,
    Filth,
    Zone,
    SmallWire,
    LowPlant,
    MoteLow,
    Shadows,
    DoorMoveable,
    Building,
    BuildingBelowTop,
    BuildingOnTop,
    Item,
    ItemImportant,
    LayingPawn,
    PawnRope,
    Projectile,
    Pawn,
    PawnUnused,
    PawnState,
    Blueprint,
    MoteOverheadLow,
    MoteOverhead,
    Gas,
    Skyfaller,
    Weather,
    LightingOverlay,
    VisEffects,
    FogOfWar,
    Darkness,
    WorldClipper,
    Silhouettes,
    MapDataOverlay,
    MetaOverlays,
    _Count
}
```

</details>

<details>
<summary>FoodType</summary>

### FoodType
All of the FoodTypeFlags in the game, I'm not sure what the numbers mean:

```
{
    None = 0,
    VegetableOrFruit = 1,
    Meat = 2,
    Fluid = 4,
    Corpse = 8,
    Seed = 0x10,
    AnimalProduct = 0x20,
    Plant = 0x40,
    Tree = 0x80,
    Meal = 0x100,
    Processed = 0x200,
    Liquor = 0x400,
    Kibble = 0x800,
    Fungus = 0x1001,
    VegetarianAnimal = 0x1F11,
    VegetarianRoughAnimal = 0x1F51,
    CarnivoreAnimal = 0xB0A,
    CarnivoreAnimalStrict = 0xA,
    OmnivoreAnimal = 0x1F1B,
    OmnivoreRoughAnimal = 0x1F5B,
    DendrovoreAnimal = 0x1A91,
    OvivoreAnimal = 0xB20,
    OmnivoreHuman = 0x1F3F
}
```

</details>

<details>
<summary>DrugCategory</summary>

### DrugCategory
All of the DrugCategories in the game, I'm not sure what the numbers mean:

```
{
    None,
    Medical,
    Social,
    Hard,
    Any
}
```

</details>
