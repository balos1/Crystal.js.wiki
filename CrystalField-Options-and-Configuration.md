# Options

There is a few configurable options for a `CrystalField` object, and they can be set using the [`setCrystalFieldConfig()` method](https://github.com/cojomojo/Crystal.js/wiki/Methods).

| Option | Type | Default | Description |
:--------|:-----|:--------|:------------|
regex | regex literal | `/[\s\S]*/` | The regex that should match valid input for the field.
trigger | string | "input" | The event that should trigger the validation check.


# More Options
These options are **potentially unsafe** to set through the [`setCrystalFieldConfig()` method](https://github.com/cojomojo/Crystal.js/wiki/Methods). Only set them if you are sure you want to.

| Option | Type | Default | Description |
:--------|:-----|:--------|:------------|
attribute | string | `data-crystal` value of the element | Type of field (name, email, phone, etc.).
lastState | boolean | false | The last state of the field (Was it valid the last check?).
timesActive | int | 0 | How many times has this field been active.