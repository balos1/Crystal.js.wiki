# The Crystal Object

| ______________ Crystal ______________ |
:---------
| [ ] rawForms  |
| [ ] crystallized |
| Prototype |

`rawForms`: An array of forms that have been stripped down to the raw element from an HTML collection.

`crystallized`: An array of `rawForms` that have been "crystallized", i.e. have had corresponding `Form` objects constructed. 

`Prototype`: The Crystal object prototype consists of the several methods. `popCrystalForm()`, `removeCrystalForm(id)`, `addCrystalForm(formEl)`, `getCrystalForm(id)`, `getCrystalField(id, attribute)`, `addCrystalField(id, fieldEl)`, `removeCrystalField(id, attribute), `setCrystalFieldConfig(id, attribute, string)`, and `selfDestruct()`. These are detailed further on the ["Methods"](https://github.com/cojomojo/Crystal.js/wiki/Methods) page.

# The Form Object

|______________ Form ________________|
:----------
| [ ] rawFields |
| { } crystallizedFields |
| Prototype | 

`rawFields`: An array of input/textarea elements that have been "crystallized", i.e. have had corresponding `CrystalField` objects constructed.

`crystallizedFields`: An object of `CrystalField` objects. (`rawFields` that have had a corresponding `CrystalField` object constructed.

`Prototype`: The Form object prototype consists of a couple useful methods.
`removeField(attribute)`, `addField(fieldEl)`, and `selfDestruct()`. These are detailed further on the ["Methods"](http://https://github.com/cojomojo/Crystal.js/wiki) page.

# The CrystalField Object
|______________CrystalField______________|
:----------
| { } defaults |
| { } config |
| Prototype |


`defaults`: An object which consists of the default configuration settings. For more information see the Wiki page, ["CrystalField Options and Configuration"](https://github.com/cojomojo/Crystal.js/wiki/CrystalField-Options-and-Configuration).

`config`: An objects which consists of the configuration settings. For more information see the Wiki page, ["CrystalField Options and Configuration"](https://github.com/cojomojo/Crystal.js/wiki/CrystalField-Options-and-Configuration).

`Prototype`: `wasActive()` and `selfDestruct()`. These are detailed further on the ["Methods"](https://github.com/cojomojo/Crystal.js/wiki/Methods) page.





