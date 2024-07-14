* FishDef extends ThingDef. All of the fields that you can use with a regular ThingDef can be used on a FishDef.

* FishDef adds a field called **fishTankSettings**. These settings are used to configure stuff for the fish tanks where the fish are grown at.

* Fields inside fishTankSettings
  - **ticksToGrow**: The ticks that will have to pass until the fish is fully grown and ready to harvest.
  - **graphicData**: Vanilla's graphicData class. We use it to show the fish growing inside the fish tank.
  - **label**: Name that will show on the fish tank's inspect pannel and messages.
  - **ticksToDie**: The ticks that will have to pass while the fish tank is out of power for the harvest to be wasted. Doesn't do anything if the fish tank doesn't have CompProperties_Power with `<compClass>CompPowerTrader</compClass>`.<br>
$\color{#58A6FF}\textsf{\Large\&#x24D8;\kern{0.2cm}\normalsize Default value is 15.000 ticks}$

* The fish tank reads the fishDef's `researchPrerequisites` and will not allow for the fish to be farmed unless all of them are satisfied.

* When the fish tank fully grows a fish, it will spawn this def. Therefore, this def has to be configured to mimmick corpses, as we're technically spawning "fish corpses".
    The def also has to have `ThingClass_Fish` set as thingClass, which substracts a bit of durability when eaten, so we mimmick how a corpse can be eaten multiple times.

<details>

<summary>XML to mimmick corpses</summary>

```xml
<!-- If i'm not wrong, these are the fields needed to make a Thing act like a corpse -->
<thingClass>Moyo2.ThingClass_Fish</thingClass>
<thingCategories Inherit="False">
  <li>CorpsesAnimal</li>
</thingCategories>
<stackLimit>1</stackLimit>
<statBases>
  <Nutrition>1</Nutrition>
</statBases>
<ingestible>
  <foodType>Corpse</foodType>
  <preferability>DesperateOnly</preferability>
  <tasteThought>AteCorpse</tasteThought>
</ingestible>

<!-- On the specific fishes, we'll need these, aswell-->
<butcherProducts>
  <customMeatDef>240</customMeatDef>
</butcherProducts>
<comps>
  <li Class="CompProperties_Rottable" />
</comps>
```

</details>
