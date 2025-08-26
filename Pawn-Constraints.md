<details>
<summary>ConstraintPawnAge</summary>

# ConstraintPawnAge
**age**: Age, in years, that gets checked to the pawn's biological years. No decimals allowed.<br>
**compareType**: Determines the comparison between the two numbers:
* **Equal**: True if the pawn's age is the same as the specified age.
* **NotEqual**: True if the pawn's age is not the same as the specified age. 
* **Over**: True if the pawn's age is over the specified age.
* **OverInclusive**: True if the pawn's age is over or equal to the specified age.
* **Under**: True if the pawn's age is under to the specified age.
* **UnderInclusive**: True if the pawn's age is under or equal to the specified age.
```xml
<constraint Class="Moyo2_HPF.ConstraintPawnAge">
    <age>7</age>
    <compareType>Over</compareType>
</constraint>
```

</details>

<details>
<summary>ConstraintPawnGender</summary>

# ConstraintPawnGender
**gender**: The gender to check against.<br>
**compareType**: Determines the comparison between the two genders:
* **Is**: True if the pawn's gender is the same as the specified gender.
* **IsNot**: True if the pawn's gender is not the same as the specified gender. 
```xml
<constraint Class="Moyo2_HPF.ConstraintPawnGender">
    <gender>Male</gender>
    <compareType>IsNot</compareType>
</constraint>
```

</details>

<details>
<summary>ConstraintPawnHediff</summary>

# ConstraintPawnHediff
**hediff**: The HediffDef to check against.<br>
**compareType**: Determines how the hediff is checked for:
* **Has**: True if the pawn's HediffSet set contains the specified HediffDef.
* **HasNot**: True if the pawn's HediffSet doesn't contain the specified HediffDef. 
```xml
<constraint Class="Moyo2_HPF.ConstraintPawnHediff">
    <hediff>Malaria</hediff>
    <compareType>Has</compareType>
</constraint>
```

</details>

<details>
<summary>ConstraintPawnRace</summary>

# ConstraintPawnRace
**race**: The race ThingDef to check against.<br>
**compareType**: Determines how the race is checked for:
* **Is**: True if the pawn is of the specified race.
* **IsNot**: True if the pawn is not of the specified race. 
```xml
<constraint Class="Moyo2_HPF.ConstraintPawnRace">
    <race>Muffalo</race>
    <compareType>IsNot</compareType>
</constraint>
```

</details>

<details>
<summary>ConstraintPawnRace</summary>

# ConstraintPawnStat
**stat**: The StatDef to check.<br>
**value**: The value of the stat to be checked against. Decimals allowed.<br>
**compareType**: Determines the comparison between the two values:
* **Equal**: True if the pawn's value in the specified stat is the same as the specified value.
* **NotEqual**: True if the pawn's value in the specified stat is not the same as the specified value. 
* **Over**: True if the pawn's value in the specified stat is over the specified value.
* **OverInclusive**: True if the pawn's value in the specified stat is over or the same as the specified value.
* **Under**: True if the pawn's value in the specified stat is the under the specified value.
* **UnderInclusive**: True if the pawn's value in the specified stat is under or the same as the specified value.
```xml
<constraint Class="Moyo2_HPF.ConstraintPawnStat">
    <stat>MoveSpeed</stat>
    <value>0.5</value>
    <compareType>Over</compareType>
</constraint>
```

</details>