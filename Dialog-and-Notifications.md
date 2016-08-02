Page contains widgets that are available in the library including example code and properties.

### Dialog - newDialog(...)
Code snippet

    -- dialog box example
    local showDialog = function()
        mui.newDialog({
            name = "dialog_demo",
            width = mui.getScaleVal(450),
            height = mui.getScaleVal(300),
            text = "Do you want to continue?",
            textX = 0,
            textY = 0,
            textColor = { 0, 0, 0, 1 },
            font = native.systemFont,
            fontSize = mui.getScaleVal(32),
            fillColor = { 1, 1, 1, 1 },
            gradientBorderShadowColor1 = { 1, 1, 1, 0.4 },
            gradientBorderShadowColor2 = { 0, 0, 0, 0.4 },
            easing = easing.inOutCubic, -- this is default if omitted
            buttons = {
                font = native.systemFont,
                okayButton = {
                    text = "Okay",
                    textColor = { 0, 0.46, 1 },
                    fillColor = { 1, 1, 1 },
                    width = mui.getScaleVal(100),
                    height = mui.getScaleVal(50),
                    callBackOkay = mui.actionForOkayDialog,
                    clickAnimation = {
                        fillColor = { 0.4, 0.4, 0.4, 0.4 },
                        time = 400
                    }
                },
                cancelButton = {
                    text = "Cancel",
                    textColor = { 0, 0.46, 1 },
                    fillColor = { 1, 1, 1 },
                    width = mui.getScaleVal(100),
                    height = mui.getScaleVal(50),
                    clickAnimation = {
                        fillColor = { 0.4, 0.4, 0.4, 0.4 },
                        time = 400
                    }
                }
            }
        })
    end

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
| `object`| Base object to move the widget by coordinate x, y|
| `layer_1` | Layer background cover all of screen (darkened area) |
| `layer_2` | Layer background of the shadow border |
| `layer_3` | Layer background of the base background color |
| `layer_4` | The text layer |
| `text` | The text content |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Toast notification - newToast(...)
Code snippet

    local showToast = function()
        mui.newToast({
            name = "toast_demo",
            text = "New Messages!",
            radius = 20,
            width = mui.getScaleVal(220),
            height = mui.getScaleVal(50),
            font = native.systemFont,
            fontSize = mui.getScaleVal(24),
            fillColor = { 0, 0, 0, 1 },
            textColor = { 1, 1, 1, 1 },
            top = mui.getScaleVal(80),
            easingIn = 500,
            easingOut = 500,
            callBack = mui.actionForButton
        })
    end

    mui.newRoundedRectButton({
        name = "newToast",
        text = "Show Toast",
        width = mui.getScaleVal(200),
        height = mui.getScaleVal(60),
        x = mui.getScaleVal(160),
        y = mui.getScaleVal(210),
        font = native.systemFont,
        textColor = { 1, 1, 1, 1 },
        fillColor = { 0.63, 0.81, 0.181 },
        radius = 10,
        callBack = showToast
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `layer_1` | Layer background of button |
| `text` | The text content |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`