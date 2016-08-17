Page contains widgets that are available in the library including example code and properties. [Download](http://www.anedix.com/fileshare/buttons-example.zip) an example project using rounded buttons and outline buttons.

Shadows can be applied to buttons and see "Shadow Properties" below for more information. 

### Sample Screenshot
-------------
![Alt text](http://www.anedix.com/images/github/button-rounded-and-rounded-outline.png "Rounded Outline Buttons and Rounded Buttons")

### Video Example
-------------
[Click to View Video](https://youtu.be/ZgdS6kIFnss) of Rounded outline buttons and rounded buttons.

-------------

### Image Button
Image buttons can be specified using a single image or two images for on/off states.

Basic image button example or single image:

        image = {
            src = "button.png", -- source image file
        }

Sprite sheet image button example using two images:

        image = {
            src = "button-sheet-demo@2x.png", -- source image file
            -- Below is optional if you have buttons on a sheet
            -- The 'sheetOptions' is directly from Corona sheets
            sheetIndex = 1, -- which frame to show for image from sheet
            touchIndex = 2, -- which frame to show for touch event
            touchFadeAnimation = true, -- helpful with shadows
            touchFadeAnimationSpeedOut = 500,
            sheetOptions = {
                -- The params below are required by Corona

                width = 252,
                height = 98,
                numFrames = 2,

                -- The params below are optional (used for dynamic image sheet selection)

                sheetContentWidth = 504,  -- width of original 1x size of entire sheet
                sheetContentHeight = 98  -- height of original 1x size of entire sheet

            }
        }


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
| `value` | value set by user |
| `text`| Text of the button |
| `layer_1` | Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
| `shadow` | Shadow of button when shadows are enabled |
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
| `value` | value set by user |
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
| `value` | value set by user |
| `text`| Text of the button |
| `layer_1`| Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
| `shadow` | Shadow of button when shadows are enabled |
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
| `value` | value set by user |
| `text`| Text of the button |
| `layer_1`| Layer shadow background of the button |
| `layer_2`| Layer background of the button and base color |
| `image` | Image of button when using images for buttons|
| `image_touch` | Image of button when user touches `image` above|
| `shadow` | Shadow of button when shadows are enabled |
Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

-------------

### Shadow Properties (used during creation of newRectButton, newRoundedRectButton and newCircleButton)

| Property        | Short Description  |
| ------------- | -----|
| `useShadow`| Boolean to enable or disable shadows for a button (default is disabled) |
| `shadowSize` | Size of shadow, it will use defaults if this is not specified |
| `shadowOpacity` | Level of opacity to use |
