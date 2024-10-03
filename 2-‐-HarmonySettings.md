A custom Def for you to be able to change variables of harmony patches without needing to recompile my code, or wait for me to change them.

<details>
<summary>Transpiler - Hadalshard</summary>

# GenStep_PreciousLump_Generate_Transpiler

### isDeepblueDrug
* Used on the deepblue drugs to show the different effects in a more readable way. Used to fire the Postfix that fixes multi stage hediffs not showing Effects.

### moodOffsetsGivenPerStage

* Used to show any mood offsets caused by the drug. There must be as many <li> as stages are in the HediffDef this modExtension is on.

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

</details>

