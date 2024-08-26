A little explanation of PawnRenderNodes, as far as I understand them.

In 1.5 they reworked the whole rendering system to make it easy to modify, anomalies use it to render tentacles, for example, vanilla uses it for everything related to pawns: hair, apparel on head or body, etc.
They're divided into 3 components:
* PawnRenderNodeProperties: Adds configurable fields like a ThingCompProperties.
* PawnRenderNode: Determines what gets drawn.
* PawnRenderNodeWorker: Determines how and where it gets drawn.

In apparel, they are added to the `<renderNodeProperties />` list, inside the `apparel` tag.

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

### XML Examples
```xml
<renderNodeProperties>
    <li Class="Moyo2.PawnRenderNodeProperties_DraftedVariant">
        <nodeClass>Moyo2.PawnRenderNode_DraftedVariant</nodeClass>
        <!-- Regular drafted variant, as helmets aren't usually different across bodytypes -->
        <workerClass>Moyo2.PawnRenderNodeWorker_HeadDraftedVariant</workerClass>
        <!-- Head Drafted Variant Worker because this is a headgear -->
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

