# This is a list of all the Crystal.js methods available.

| Method |  Params  | Return Value | Description |
:--------|:---------|:------------:|-------------|
popCrystalForm() | none | void | Pops the last element of both the `rawForms` and `crystallized` arrays.
removeCrystalForm(id) | the "data-crystal-id" of the form element to be removed | void |  Removes the given element from the `rawForms` and `crystallized` arrays.  
addCrystalForm(formEl) | a raw HTML form | void | Adds the the given form to the `rawForms` and `crystallized` arrays.
getCrystalForm(id) | the "data-crystal-id" of the form to get | `CrystalForm` | Gets a `CrystalForm` 
getCrystalField(id, attribute) | the "data-crystal-id" of the form the field belongs to, the "data-crystal" value of the the element | `CrystalField` | Gets a `CrystalField`.
addCrystalField(id, fieldEl) | the "data-crystal-id" of the form to add to, a raw HTML input/textarea element | none | Add a field to a `CrystalForm`. 
removeCrystalField(id, attribute) |  the "data-crystal-id" of the form element the field belongs to, the "data-crystal" value of the the field element | none | Removes a field from a CrystalForm's `rawFields` and `crystallizedFields` arrays.
setCrystalFieldConfig(id, attribute, config) |  the "data-crystal-id" of the form element the field belongs to, the "data-crystal" value of the the field element, a [CrystalField config object]() | void | Sets the configurable options of a `CrystalField`.
selfDestruct() | none | void | Properly "destroys" a Crystal instance. 

# Some Other Methods
These are available for use, and are used internally, but are probably more inconvenient to use than the ones listed above.

| Method | Params | Return Value | Description |
:--------|:-------|:-------------|:------------|
CrystalForm.removeField(attribute) | the "data-crystal" value of the field element | void | Removes a field from  the `crystallizedFields`  and `rawFields` properties of a `CrystalForm` object
CrystalForm.addField(fieldEl) | an HTML input/textarea  element | void | Adds a field to `crystallizedFields`and 
`rawFields` properties of a `CrystalFrom` object.  
CrystalForm.selfDestruct() | none | void | Properly "destroys" a `CrystalForm` instance.
CrystalField.wasActive() | none | int | Returns how many times an element has been active. 
CrystalField.selfDestruct() | none | void | Properly "destroys" a `CrystalField` instance.