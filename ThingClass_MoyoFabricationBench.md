This thingClass is meant to go on the `abysstech production bench`, although you can use it somewhere else if you find it useful. This is what it does:

* Before this building gets destroyed, it will look for `CompAffectedByFacilities`.<br>
  If it has the comp, it will go through all the facilities linked to this building, and if any of those has the XML tag `selectable` as **false**, it will either **minify** it or **destroy it returning all the materials**.