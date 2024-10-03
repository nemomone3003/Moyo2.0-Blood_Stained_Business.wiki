We're sharing the same mod extension for all our purposes. So I'll be listing all of our fields here and explaining what they do. Also I'll be dropping an example XML to help you understand.

<details>
<summary>DeepblueDrugEffectsSettings</summary>

# DeepblueDrugEffectsSettings

* isDeepblueDrug<br>
    Used on the deepblue drugs to show the different effects in a more readable way. Used to fire the Postfix that fixes multi stage hediffs not showing Effects.

* moodOffsetsGivenPerStage<br>
  Used to show any mood offsets caused by the drug. There must be as many \<li> as stages are in the HediffDef this modExtension is on.

```xml
<modExtensions>
  <li Class="Moyo2.Moyo2_modExtension">
    <deepblueDrugEffectsSettings>
      <isDeepblueDrug>true</isDeepblueDrug>
      <moodOffsetsGivenPerStage>
        <li>18</li>
        <li>25</li>
        <li>37</li>
        <li>55</li>
        <li>77</li>
      </moodOffsetsGivenPerStage>
    </deepblueDrugEffectsSettings>
  </li>
</modExtensions>
```

![Effects shown on Joy](https://cdn.discordapp.com/attachments/1035726993301450803/1288516369780047872/image.png?ex=66f577e2&is=66f42662&hm=dde34eadd96cb141bfcb51b2be619350bf1e83b0c2c9fb9078ef161e3688d03d&)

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

