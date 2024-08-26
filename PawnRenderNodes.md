A little explanation of PawnRenderNodes, as far as I understand them.

In 1.5 they reworked the whole rendering system to make it easy to modify, anomalies use it to render tentacles, for example, vanilla uses it for everything related to pawns: hair, apparel on head or body, etc.
They're divided into 3 components:
* PawnRenderNodeProperties: Adds configurable fields like a ThingCompProperties.
* PawnRenderNode: Determines what gets drawn.
* PawnRenderNodeWorker: Determines how and where it gets drawn.

<details>
<summary>DraftedVariant</summary>

# DraftedVariant
All of the PawnRenderNodes from the DraftedVariant family are used to display 2 different textures depending on whether the pawn is drafted or not.

**Workers**
* PawnRenderNodeWorker_BodyDraftedVariant. Use this worker for apparel that goes on the body.
* PawnRenderNodeWorker_HeadDraftedVariant. Use this worker for apparel that goes on the head.

**Nodes**
* PawnRenderNode_DraftedVariant. Use this node for apparel that don't have variations depending on body.
* PawnRenderNode_GenderedDraftedVariant. Use this node for apparel that have variations depending on the body of the pawn.

**Properties**

* PawnRenderNodeProperties_DraftedVariant. The configurable fields of the DraftedVariants are:

  * draftedTexPath: The texPath that will be used when the pawn is drafted.
  * undraftedTexPath: The texPath that will be used when the pawn is undrafted.

<details>
<summary>XML Examples</summary>

```xml
<modExtensions>
  <li Class="Moyo2.Moyo2_modExtension">
    <FishDefs>
      <li>Fish1_defName</li>
      <li>Fish2_defName</li>
    </FishDefs>
  </li>
</modExtensions>
```
</details>

</details>

