# `@FormField`

An `@FormField` is used in a form's structure to define the inclusion of an input control. Data entered into the input control is directly linked to the variable associated with the `@FormField`, allowing for dynamic integration with the form.

## Params
| Name        | Type        | Default             | Description                                                                                                             |
|-------------|-------------|---------------------|-------------------------------------------------------------------------------------------------------------------------|
| label       | `String`    | `""`                | label to be displayed above the input control (`.form-label-field`)                                                     |
| placeholder | `String`    | `""`                | label to be displayed within the input control                                                                          |
| context     | `String`    | `""`                | label to be displayed below the input control (`.form-context-field`)                                                   |
| type        | `FieldType` | `FieldType.TEXT`    | input control to display from the [input collection](https://github.com/HugoQuinn2/fxpopup/wiki/InputsControl)                                   |
| icon        | `FxPopIcon` | `FxPopIcon.NOTHING` | icon from the [icon collection](https://github.com/HugoQuinn2/fxpopup/wiki/Icons) to be displayed, it will be displayed within the input control |
| disable     | `boolena`   | `false`             | disabled input control                                                                                                  |
| required    | `boolena`   | `false`             | The input control inputs cannot be null or empty.                                                                       |
| toolTip     | `String`    | `""`                | Add a ToolTip to the input control                                                                                      |
