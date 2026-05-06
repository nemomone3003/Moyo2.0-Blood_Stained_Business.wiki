Adds turrets to apparel.

### Fields
* **turretDef**: The ThingDef of the weapon that will become the turret.
* **angleOffset**: Initial angle offset the turret will be spawned with.

```xml
<comps>
  <li Class="Moyo2.CompProperties_ApparelTurret">
    <turretDef>Gun_ChargeBlasterTurret</turretDef>
    <angleOffset>-90</angleOffset>
  </li>
</comps>
```
### Requirements
For the turret to work you'll need two things:
* Set the apparel's tickerType to Normal.
* Set up a PawnRenderNode with PawnRenderNode_ApparelTurret as it's class and PawnRenderNodeWorker_ApparelTurret and it's worker, like so:
```xml
<renderNodeProperties>
  <li>
    <nodeClass>Moyo2.PawnRenderNode_ApparelTurret</nodeClass>
    <workerClass>Moyo2.PawnRenderNodeWorker_ApparelTurret</workerClass>
    <parentTagDef>Body</parentTagDef>
    <overrideMeshSize>(1, 1)</overrideMeshSize>
    <baseLayer>20</baseLayer>
    <pawnType>Any</pawnType>
    <shaderTypeDef>Cutout</shaderTypeDef>
    <drawData>
      <dataWest>
        <rotationOffset>180</rotationOffset>
      </dataWest>
    </drawData>
  </li>
</renderNodeProperties>