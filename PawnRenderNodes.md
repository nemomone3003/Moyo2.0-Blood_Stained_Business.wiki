A little explanation of PawnRenderNodes, as far as I understand them.

In 1.5 they reworked the whole rendering system to make it easy to modify, anomalies use it to render tentacles, for example, vanilla uses it for everything related to pawns: hair, apparel on head or body, etc.
They're divided into 3 components:
* PawnRenderNodeProperties: Adds configurable fields like a ThingCompProperties.
* PawnRenderNode: Determines what gets drawn.
* PawnRenderNodeWorker: Determines how and where it gets drawn.

In apparel, they are added to the `<renderNodeProperties />` list, inside the `apparel` tag.

<details>
<summary>PawnRenderNodeProperties_Gendered</summary>

# PawnRenderNodeProperties_Gendered
All of our PawnRenderNodesProperties inherit from it, and all of our PawnRenderNodes require it, so it must be written when using ours.
It adds a single field `<gendered>` which can be true or false:
* When `<gendered>` is true, it will look for the path appending the pawn's bodytype to the texpath, similar to shirts.
* When `<gendered>` is false, it will directly look for the path, similar to helmets.

</details>

<details>
<summary>DraftedVariant</summary>

# DraftedVariant
Displays 2 different textures depending on whether the pawn is drafted or not.

**Properties**

* PawnRenderNodeProperties_DraftedVariant. The configurable fields of the DraftedVariants are:

  * draftedTexPath: The texPath that will be used when the pawn is drafted.
  * undraftedTexPath: The texPath that will be used when the pawn is undrafted.

**Workers**
* PawnRenderNodeWorker_BodyDraftedVariant. Use this worker for apparel that goes on the body.
* PawnRenderNodeWorker_HeadDraftedVariant. Use this worker for apparel that goes on the head.

**Nodes**
* Automatically added by the Properties

### XML Examples
```xml
<renderNodeProperties>
<li Class="Moyo2.PawnRenderNodeProperties_DraftedVariant">
	<workerClass>Moyo2.PawnRenderNodeWorker_HeadDraftedVariant</workerClass>
	<undraftedTexPath>Apparel/LighthouseArmor/EGvisor_up</undraftedTexPath>
	<draftedTexPath>Apparel/LighthouseArmor/EGvisor_down</draftedTexPath>
	<visibleFacing>
		<li>East</li>
		<li>North</li>
		<li>West</li>
		<li>South</li>
	</visibleFacing>
	<baseLayer>73</baseLayer>
</li>
</renderNodeProperties>
```

</details>

<details>
<summary>CustomPath</summary>

# CustomPath
Allows to attach new graphics to an Apparel.

This rendernode is technically not needed anymore since they fixed the bug that required me to do it, but we have more control over the masks with it.

**Properties**

* No custom one, we use PawnRenderNodeProperties_Gendered.

**Workers**
* Don't specify any worker for body graphics.
* PawnRenderNodeWorker_Apparel_Head_Offset. Use this one for head graphics.

**Nodes**
* PawnRenderNode_ApparelCustomPath. Fetches the texPath from the PawnRenderNodeProperties.

### XML Examples
```xml
<renderNodeProperties>
<!-- Cloak -->
<li Class="Moyo2.PawnRenderNodeProperties_Gendered">
	<nodeClass>Moyo2.PawnRenderNode_ApparelCustomPath</nodeClass>
	<workerClass>PawnRenderNodeWorker_Apparel_Body</workerClass>
	<texPath>Apparel/Cartel/CartelCloak</texPath>
	<visibleFacing>
		<li>East</li>
		<li>North</li>
		<li>West</li>
		<li>South</li>
	</visibleFacing>
	<baseLayer>21</baseLayer>
	<gendered>true</gendered>
</li>
<!-- Hood -->
<li Class="Moyo2.PawnRenderNodeProperties_Gendered">
	<nodeClass>Moyo2.PawnRenderNode_ApparelCustomPath</nodeClass>
	<workerClass>Moyo2.PawnRenderNodeWorker_Apparel_Head_Offset</workerClass>
	<texPath>Apparel/Cartel/CartelHood</texPath>
	<visibleFacing>
		<li>East</li>
		<li>North</li>
		<li>West</li>
		<li>South</li>
	</visibleFacing>
	<baseLayer>73</baseLayer>
</li>
</renderNodeProperties>
```

</details>

<details>
<summary>ApparelTurret</summary>

# CustomPath
Meant to work with CompProperties_ApparelTurret. They automatically draw the turret defined in that comp.

**Workers**
* PawnRenderNode_ApparelTurret.

**Nodes**
* PawnRenderNodeWorker_ApparelTurret.

**Properties**
* No custom one, it has the base RenderNodeProperties fields.

</details>