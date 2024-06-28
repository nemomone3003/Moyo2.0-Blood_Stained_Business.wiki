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
