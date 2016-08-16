Page contains widgets that are available in the library including example code and properties.

### Checkbox - newCheckBox(...)
Code snippet

    -- checkbox example
    mui.newCheckBox({
        name = "check",
        text = "check_box_outline_blank",
        width = mui.getScaleVal(50),
        height = mui.getScaleVal(50),
        x = mui.getScaleVal(360),
        y = mui.getScaleVal(120),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 0.3, 0.3, 0.3 },
        textAlign = "center",
        value = 500,
        callBack = mui.actionForCheckbox
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `icon` | The text button from material font |
| `value` | value set by user |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Text Box - newTextBox(...)
Code snippet

    mui.newTextBox({
        name = "textbox_demo1",
        labelText = "Secret Text Box",
        text = "I am hidden in view\nYes, me too!\nFood\nDrink\nDesert",
        font = native.systemFont,
        fontSize = mui.getScaleVal(46),
        width = mui.getScaleVal(400),
        height = mui.getScaleVal(200),
        x = mui.getScaleVal(240),
        y = mui.getScaleVal(750),
        activeColor = { 0.12, 0.67, 0.27, 1 },
        inactiveColor = { 0.4, 0.4, 0.4, 1 },
        callBack = mui.textfieldCallBack,
        isEditable = true,
        scrollView = scrollView
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `label` | The text text label above the field |
| `object`| Base object to move the widget by coordinate x, y|
| `value` | The value of the text box the user entered |
| `layer_1` | Layer which is clickable |
| `layer_2` | Native text field |
| `layer_3` | Fake text field |
| `layer_4` | Line beneath input field |
| `layer_5` | Line animated with fade in/out |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Text Field - newTextField(...)
Code snippet

    mui.newTextField({
        name = "textfield_demo",
        labelText = "Subject",
        text = "Hello, world!",
        font = native.systemFont,
        width = mui.getScaleVal(400),
        height = mui.getScaleVal(46),
        x = mui.getScaleVal(240),
        y = mui.getScaleVal(400),
        activeColor = { 0, 0, 0, 1 },
        inactiveColor = { 0.5, 0.5, 0.5, 1 },
        callBack = mui.textfieldCallBack
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `label` | The text text label above the field |
| `object`| Base object to move the widget by coordinate x, y|
| `value` | The value of the text field the user entered |
| `layer_1` | Layer which is clickable |
| `layer_2` | Native text field |
| `layer_3` | Fake text field |
| `layer_4` | Line beneath input field |
| `layer_5` | Line animated with fade in/out |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Radio Button Group - newRadioGroup(...)
Code snippet

    -- radio button group example
    mui.newRadioGroup({
        name = "radio_demo",
        width = mui.getScaleVal(30),
        height = mui.getScaleVal(30),
        x = mui.getScaleVal(120),
        y = mui.getScaleVal(40),
        layout = "horizontal",
        labelFont = native.systemFont,
        textColor = { 0, 0, 0 },
        labelColor = { 0, 0, 0 },
        callBack = mui.actionForRadioButton,
        list = {
            { key = "Cookie", value = "1", isChecked = false },
            { key = "Fruit Snack", value = "2", isChecked = false },
            { key = "Grape", value = "3", isChecked = true }
        }
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |
| `icon`| Icon of the button from the material font |
| `label`| Text of button |

Get property by mui.getChildWidgetProperty("name_of_parent_widget", "property_name", <index_number>) and index_number starts at 1. "Cookie" from above would have the index value of 1.

***

### Select drop down - newSelect(...)
Code snippet

    -- create a drop down list
    local numOfRowsToShow = 3
    mui.newSelect({
        name = "selector_demo1",
        labelText = "Favorite Food",
        text = "Apple",
        font = native.systemFont,
        textColor = { 0.4, 0.4, 0.4 },
        fieldBackgroundColor = { 1, 1, 1, 1 },
        rowColor = { default={ 1, 1, 1, 1 }, over={ 1, 0.5, 0, 0.2 } }, -- default is the highlighting
        touchpointColor = { 0.4, 0.4, 0.4 }, -- the touchpoint color
        activeColor = { 0.12, 0.67, 0.27, 1 },
        inactiveColor = { 0.4, 0.4, 0.4, 1 },
        strokeColor = { 0.4, 0.4, 0.4, 1 },
        strokeWidth = 2,
        width = mui.getScaleVal(400),
        height = mui.getScaleVal(46),
        listHeight = mui.getScaleVal(46) * numOfRowsToShow,
        x = mui.getScaleVal(240),
        y = mui.getScaleVal(350),
        callBackTouch = mui.onRowTouchSelector,
        scrollListener = nil,
        list = { -- if 'key' use it for 'id' in the table row
            { key = "Row1", text = "Apple", value = "Apple", isCategory = false },
            { key = "Row2", text = "Cookie", value = "Cookie", isCategory = false },
            { key = "Row3", text = "Pizza", value = "Pizza", isCategory = false },
            { key = "Row4", text = "Shake", value = "Shake", isCategory = false },
            { key = "Row5", text = "Shake 2", value = "Shake 2", isCategory = false },
            { key = "Row6", text = "Shake 3", value = "Shake 3", isCategory = false },
            { key = "Row7", text = "Shake 4", value = "Shake 4", isCategory = false },
            { key = "Row8", text = "Shake 5", value = "Shake 5", isCategory = false },
            { key = "Row9", text = "Shake 6", value = "Shake 6", isCategory = false },
        },
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |
| `label`| Text of button |
| `layer_1`| Clickable area |
| `layer_2`| Icon arrow from material font |
| `layer_3`| Line beneath select box |

Get property by mui.getWidgetProperty("name_of_widget", "property_name")

***

### Slider - newSlider(...)
Code snippet

    -- horizontal slider (vertical in development)
    mui.newSlider({
        name = "slider_demo",
        width = mui.getScaleVal(200),
        height = mui.getScaleVal(4),
        x = mui.getScaleVal(160),
        y = mui.getScaleVal(440),
        radius = mui.getScaleVal(12),
        colorOff = { 1, 1, 1, 1 },
        color = { 0.63, 0.81, 0.181 },
        startPercent = 30,
        callBackMove = mui.sliderCallBackMove,
        callBack = mui.sliderCallBack
    })
    mui.newSlider({
        name = "slider_demo2",
        width = mui.getScaleVal(200),
        height = mui.getScaleVal(4),
        x = mui.getScaleVal(160),
        y = mui.getScaleVal(490),
        radius = mui.getScaleVal(12),
        colorOff = { 1, 1, 1, 1 },
        color = { 0.31, 0.65, 0.03, 1 },
        startPercent = 60,
        callBackMove = mui.sliderCallBackMove,
        callBack = mui.sliderCallBack
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |
| `layer_1`| Clickable area |
| `layer_2`| Progress indicator |
| `layer_3`| Draggable circle |

Get property by mui.getWidgetProperty("name_of_widget", "property_name")

***

### Toggle Switch - newToggleSwitch(...)
Code snippet

    -- toggle switch example
    mui.newToggleSwitch({
        name = "switch_demo",
        size = mui.getScaleVal(55),
        x = mui.getScaleVal(360),
        y = mui.getScaleVal(220),
        textColorOff = { 0.57, 0.85, 1, 1 },
        textColor = { 0.25, 0.75, 1, 1 },
        backgroundColor = { 0.74, 0.88, 0.99, 1 },
        backgroundColorOff = { 0.82, 0.95, 0.98, 1 },
        isChecked = true,
        value = 100, -- if switch is in the on position it's 100 else nil
        callBack = mui.actionForSwitch
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |
| `layer_1`| Clickable area |
| `layer_2`| Middle area rectangle |
| `layer_3`| Circle area left |
| `layer_4`| Circle area right |
| `layer_5`| Circle used for toggle|

Get property by mui.getWidgetProperty("name_of_widget", "property_name")