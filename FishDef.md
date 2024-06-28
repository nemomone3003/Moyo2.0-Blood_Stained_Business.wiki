* FishDef extends ThingDef. All of the fields that you can use with a regular ThingDef can be used on a FishDef.

* When the fish tank fully grows a fish, it will spawn this very same def. This def, therefore, has to be configured to mimmick corpses, as we're spawning "fish corpses":



* FishDef adds a field called **fishTankSettings**. These settings are used to configure stuff for the fish tanks where the fish are grown at.

* Fields inside fishTankSettings
  - **ticksToGrow**: The ticks that will have to pass until the fish is fully grown and ready to harvest.
  - **graphicData**: Vanilla's graphicData class. We use it to show the fish growing inside the fish tank.
  - **label**: Name that will show on the fish tank's inspect pannel and messages.
  - **ticksToDie**: The ticks that will have to pass while the fish tank is out of power for the harvest to be wasted. Doesn't do anything if the fish tank doesn't have CompProperties_Power with `<compClass>CompPowerTrader</compClass>`.
    - <code style="color : name_color">text</code>

