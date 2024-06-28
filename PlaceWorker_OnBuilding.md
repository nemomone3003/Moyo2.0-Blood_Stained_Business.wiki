* This placeworker goes on a building with `CompProperties_Facility`. The building this placeworker goes in needs to have the following XML tags:

```xml
<isEdifice>false</isEdifice>
<altitudeLayer>BuildingOnTop</altitudeLayer>
<!-- Or any other layer that's higher than the one the building with 'CompProperties_AffectedByFacilities' has-->
```

* The placeworker will prevent our building from being placed unless ALL of its cells are on another building that has `CompProperties_AffectedByFacilities`, and that has this building's defName inside the other's `linkableFacilities` list.