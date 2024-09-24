We're sharing the same mod extension for all our purposes. So I'll be listing all of our fields here and explaining what they do. Also I'll be dropping an example XML to help you understand.

<details>
<summary>Presence without fields</summary>

# HediffDef
* Having the modExtension empty on HediffDefs will force the game to show all of the effects of all of the stages.
* Used on the deepblue drugs to show the different effects in a more readable way.
```xml
<modExtensions>
  <li Class="Moyo2.Moyo2_modExtension" />
</modExtensions>
```
</details>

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

