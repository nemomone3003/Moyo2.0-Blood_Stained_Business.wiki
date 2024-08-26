A little explanation of PawnRenderNodes, as far as I understand them.

In 1.5 they reworked the whole rendering system to make it easy to modify, anomalies use it to render tentacles, for example, vanilla uses it for everything related to pawns: hair, apparel on head or body, etc.
They're divided into 3 components:
* PawnRenderNodeProperties: Adds configurable fields like a ThingCompProperties.
* PawnRenderNode: Determines what gets drawn.
* PawnRenderNodeWorker: Determines how and where it gets drawn.

<details>
<summary>DraftedVariant</summary>

# DraftedVariant
All of the pawn render nodes of the DraftedVariant family are used to display 2 different textures depending on if the pawn is drafted or not.

Workers: PawnRenderNodeWorker_BodyDraftedVariant for apparel that goes on the body. PawnRenderNodeWorker_HeadDraftedVariant for apparel that goes on the head.
Nodes: PawnRenderNode_DraftedVariant, for apparel that don't have variations depending on body. PawnRenderNode_GenderedDraftedVariant, for apparel that have variations depending on the body of the pawn.
Properties: PawnRenderNodeProperties_DraftedVariant has 2 fields which are self explanatory: draftedTexPath qnd undraftedTexPath
</details>

