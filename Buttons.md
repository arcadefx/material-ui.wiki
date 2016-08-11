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
        callBack = nil -- put a real callback here
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1` | Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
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

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `icon`| Icon of the button from the material font |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Rect Button - newRectButton(...)
Code snippet

    mui.newRectButton({
        name = "switchSceneButton",
        text = "Switch Scene",
        width = mui.getScaleVal(200),
        height = mui.getScaleVal(60),
        x = mui.getScaleVal(160),
        y = mui.getScaleVal(120),
        font = native.systemFont,
        fillColor = { 0.25, 0.75, 1, 1 },
        textColor = { 1, 1, 1 },
        touchpoint = true,
        callBack = mui.actionSwitchScene,
        callBackData = { 
            sceneDestination = "fun", -- scene file to go to minus the .lua
            sceneTransitionColor = { 0, 0.73, 1 }
        } -- scene fun.lua
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Rounded Rect Button - newRoundedRectButton(...)
Code snippet

    mui.newRoundedRectButton({
        name = "newDialog",
        text = "Open Dialog",
        width = mui.getScaleVal(200),
        height = mui.getScaleVal(60),
        x = mui.getScaleVal(160),
        y = mui.getScaleVal(220),
        font = native.systemFont,
        gradientShadowColor1 = { 0.9, 0.9, 0.9, 255 },
        gradientShadowColor2 = { 0.9, 0.9, 0.9, 0 },
        gradientDirection = "up",
        textColor = { 1, 1, 1 },
        radius = 10,
        callBack = showDialog
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the button by coordinate x, y|
| `text`| Text of the button |
| `layer_1`| Layer shadow background of the button |
| `layer_2`| Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`
