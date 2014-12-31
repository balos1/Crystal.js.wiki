# The Crystal Object

| ______________ Crystal ______________ |
:---------
| [ ] rawForms  |
| [ ] crystallized |
| Prototype |

`rawFroms`: An array of forms that have been stripped down to the raw element from an HTML collection.

`crystallized`: An array of `rawForms` that have been "crystallized", i.e. have had corresponding `Form` objects constructed. 

`Prototype`: The Crystal object prototype consists of the several methods. `popForm()`, `removeForm(id)`, `addForm(formEl)`, `getForm(id)`, `getField(id, attribute)`, and `setFieldConfig(id, attribute, string)`. These are detailed further on the ["Methods"](http://https://github.com/cojomojo/Crystal.js/wiki) page.

# The Form Object

|______________ Form ________________|
:----------
| [ ] rawFields |
| { } crystallizedFields |
| Prototype | 

`rawFields`: An array of input/textarea elements that have been "crystallized", i.e. have had corresponding `CrystalField` objects constructed.

`crystallizedFields`: An object of `CrystalField` objects. (`rawFields` that have had a corresponding `CrystalField` object constructed.

`Prototype`: The Form object prototype consists of a couple useful methods.
`removeField(attribute)`, and `addField(fieldEl)`.

# The CrystalField Object
|______________CrystalField______________|
:----------
| { } defaults |
| { } config |
| Prototype |









