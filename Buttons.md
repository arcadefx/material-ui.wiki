
`mui.getWidgetProperty("name_of_widget", "property_name")`

### Circle Button - newCircleButton(...)
Code snippet

    mui.newCircleButton({
        name = "alice-button",
        text = "date_range",
        radius = mui.getScaleVal(46),
        x = mui.getScaleVal(500),
        y = mui.getScaleVal(120),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 1, 1, 1, 1 },
        fillColor = { 0.25, 0.75, 1, 1 },
        fontColor = { 0.7, 0.7, 0.7, 1 }, -- non-select items
        fontColorSelected = { 0, 0, 0, 1 }, -- selected items
        columnColor = { 1, 1, 1, 1 }, -- background color for columns
        strokeColor = { 0.25, 0.75, 1, 1 }, -- the border color around widget
        callBack = showDatePicker -- do not like wheel picker on native device.
    })

### Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1` | Layer background of the button and base color
Access by `mui.getWidgetProperty("name_of_widget", "property_name")`

### Icon Button - newIconButton(...)

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `icon`| Icon of the button from the material font |

### Radio Button - newRadioButton(...)

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `icon`| Icon of the button from the material font |
| `label`| Text of button |

### Rect Button - newRectButton(...)

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer background of the button and base color |

### Rounded Rect Button - newRoundedRectButton(...)

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer shadow background of the button |
| `layer_2`| Layer background of the button and base color |
