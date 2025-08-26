Allows Pawns and Things to produce harvestable resources, aimed to be as configurable through XML as possible.

### Fields
* **thingDef**: The ThingDef of the resource produced by the pawn.
* **intervalDays**: The days it takes for the resource to be ready to be harvested.
* **amount**: The amount of items produced per harvest.
* **translationKey**: Translation key for the text that shows bottom left when selecting the pawn. Example:
  ```xml
  <inspectText>Resource progress</inspectText> <!-- Ingame, it will look like "Resource progress: 30%" -->`
  ```
* **affectedByHunger**: When enabled, the production rate will be reduced based on the hunger of the pawn.
* **harvestJobDef**: The JobDef pawns will do when harvesting the resource off the pawn.
* **constraint**: Allows you to limit the production of the resource. More info here.
* **speedAffectedStats**: List of stats that affect the production rate of the resource.
* **productAffectedStats**: List of stats that affect the amount of items produced when harvested.<br>
  Both speedAffectedStats and productAffectedStats work following the same structure:
  ```xml
  <li>
      <statDef>MoveSpeed</statDef> <!-- The StatDef to use -->
      <offset>-1.0</offset> <!-- Additional offset that gets added to the value of the stat. Defaults to 0. -->
      <multiplier>1.0</multiplier> <!-- Multiplies the result of the stat value + offset. Defaults to 1. -->
  </li>
