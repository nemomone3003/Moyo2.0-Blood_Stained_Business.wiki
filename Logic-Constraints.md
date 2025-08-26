<details>
<summary>ConstraintAndOp </summary>

# ConstraintAndOp (Probably to be renamed to ConstraintAND)
Is enabled when **all** conditions inside the list are met.
```xml
<constraint Class="Moyo2_HPF.ConstraintAndOp">
    <constraints> <!-- Pawn between 7 and 16, non inclusive -->
        <li Class="Moyo2_HPF.ConstraintPawnAge">
            <age>7</age>
            <compareType>Over</compareType>
        </li>
        <li Class="Moyo2_HPF.ConstraintPawnAge">
            <age>16</age>
            <compareType>Under</compareType>
        </li>
    </constraints>
</constraint>
```

</details>

<details>
<summary>ConstraintAndOp </summary>

# ConstraintOrOp (Probably to be renamed to ConstraintOR)
Is enabled when **any** condition inside the list are met.
```xml
<constraint Class="Moyo2_HPF.ConstraintOrOp">
    <constraints> <!-- Only 7 and 8 year old pawns -->
        <li Class="Moyo2_HPF.ConstraintPawnAge">
            <age>7</age>
            <compareType>Equals</compareType>
        </li>
        <li Class="Moyo2_HPF.ConstraintPawnAge">
            <age>8</age>
            <compareType>Equals</compareType>
        </li>
    </constraints>
</constraint>
```

</details>

<details>
<summary>ConstraintAndOp </summary>

# ConstraintNotOp (Probably to be renamed to ConstraintNOT)
Flips the condition.
```xml
<constraint Class="Moyo2_HPF.ConstraintNotOp">
    <!-- Flips the condition, which would be read as pawns whose age is NOT EQUAL to 7 -->
    <constraint Class="Moyo2_HPF.ConstraintPawnAge"> 
        <age>7</age>
        <compareType>Equals</compareType>
    </constraint>
</constraint>
```

</details>