This is a list of all the Crystal.js methods available.

| Method |  Params  | Return Value | Description |
:--------|:---------|:------------:|-------------|
Crystal.popCrystalForm() | none | void | Pops the last element of both the `rawForms` and `crystallized` arrays.
Crystal.removeCrystalForm(id) | the "data-crystal-id" of the form element to be removed | void |  Removes the given element from the `rawForms` and `crystallized` arrays.  
Crystal.addCrystalForm(formEl) | A raw HTML form | void | Adds the the given form to the `rawForms` and `crystallized` arrays.
Crystal.getCrystalForm(id) | the "data-crystal-id" of the form to get | `CrystalForm` | Gets a `CrystalForm` 
Crystal.getCrystalField(id, attribute) | the "data-crystal-id" of the form the field belongs to, the "data-crystal" value of the the element | `CrystalField` | Gets a `CrystalField`
Crystal.setCrystalFieldConfig(id, attribute, config) |  the "data-crystal-id" of the form element the field belongs to, the "data-crystal" value of the the field element, a [CrystalField config object]() | void | Sets the configurable options of a `CrystalField`

