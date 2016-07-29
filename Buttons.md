Page contains widgets that are available in the library including example code and properties.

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
        callBack = nil -- put a real callback here
    })

### Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1` | Layer background of the button and base color
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Icon Button - newIconButton(...)
Code snippet

    mui.newIconButton({
        name = "plus",
        text = "help",
        width = mui.getScaleVal(50),
        height = mui.getScaleVal(50),
        x = mui.getScaleVal(60),
        y = mui.getScaleVal(40),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 0.25, 0.75, 1, 1 },
        textAlign = "center",
        callBack = mui.actionSwitchScene,
        callBackData = {
            sceneDestination = "onboard", -- this is another scene file to go to minus the .lua
            sceneTransitionColor = { 0.08, 0.9, 0.31 }
        }
    })

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `icon`| Icon of the button from the material font |
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Radio Button - newRadioButton(...)
Code snippet

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `icon`| Icon of the button from the material font |
| `label`| Text of button |
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Rect Button - newRectButton(...)
Code snippet

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer background of the button and base color |
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Rounded Rect Button - newRoundedRectButton(...)
Code snippet

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer shadow background of the button |
| `layer_2`| Layer background of the button and base color |
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`
