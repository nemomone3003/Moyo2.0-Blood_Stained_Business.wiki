A little explanation of PawnRenderNodes, as far as I understand them.
In 1.5 they reworked the whole rendering system to make it easy to modify, anomalies use it to render tentacles, for example, vanilla uses it for everything related to pawns: hair, apparel on head or body, etc.
They're divided into 3 components: PawnRenderNodeProperties, which are configurable fields like a ThingCompProperties, the PawnRenderNode, which determines what gets drawn, and the PawnRenderNodeWorker, which says how and where.

<details>
<summary>FishDefs</summary>

# FishDefs
* This field is meant to be used on buildings with the **ThingClass_FishTank** thingClass.
* This field is a list of **Moyo2.FishDef** items.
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

