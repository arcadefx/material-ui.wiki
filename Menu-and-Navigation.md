Page contains widgets that are available in the library including example code and properties.

### Navigation Bar - newNavbar(...)
Code snippet

    -- put navbar on bottom. this is to stay on top of other widgets.
    -- supported widget types are : "RRectButton", "RectButton", "IconButton", "Slider", "TextField"
    mui.newNavbar({
        name = "navbar_demo",
        --width = mui.getScaleVal(500), -- defaults to display.contentWidth
        height = mui.getScaleVal(70),
        left = 0,
        top = 0,
        fillColor = { 0.63, 0.81, 0.181 },
        activeTextColor = { 1, 1, 1, 1 },
        padding = mui.getScaleVal(10),
    })
    mui.newIconButton({
        name = "menu",
        text = "menu",
        width = mui.getScaleVal(50),
        height = mui.getScaleVal(50),
        x = mui.getScaleVal(0),
        y = mui.getScaleVal(0),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 1, 1, 1 },
        textAlign = "center",
        callBack = showSlidePanel2
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `layer_1` | The navbar and background  |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Slide out Panel / Menu - newSlidePanel(...)
Code snippet

    -- slide panel example
    local showSlidePanel = function(event)
        mui.newSlidePanel({
            name = "slidepanel-demo",
            title = "MUI Demo", -- leave blank for no panel title text
            titleAlign = "center",
            font = native.systemFont,
            width = mui.getScaleVal(400),
            titleFontSize = mui.getScaleVal(30),
            titleFontColor = { 1, 1, 1, 1 },
            titleFont = native.systemFont,
            titleBackgroundColor = { 0.25, 0.75, 1, 1 },
            fontSize = mui.getScaleVal(20),
            fillColor = { 1, 1, 1, 1 }, -- background color
            buttonToAnimate = "slidepanel-button",
            callBack = mui.actionForSlidePanel,
            callBackData = {
                item = "cake"
            },
            labelColor = { 0.3, 0.3, 0.3, 1 }, -- active
            labelColorOff = { 0.5, 0.5, 0.5, 1 }, -- non-active
            buttonHeight = mui.getScaleVal(60),
            buttonHighlightColor = { 0.5, 0.5, 0.5 },
            buttonHighlightColorAlpha = 0.5,
            lineSeparatorHeight = mui.getScaleVal(1),
            list = {
                { key = "Home", value = "1", icon="home", labelText="Home", isActive = true },
                { key = "Newsroom", value = "2", icon="new_releases", labelText="News", isActive = false },
                { key = "Location", value = "3", icon="location_searching", labelText="Location Information", isActive = false },
                { key = "To-do", value = "4", icon="view_list", labelText="To-do", isActive = false },
                { key = "LineSeparator" },
                { key = "To-do 2", value = "To-do 2", icon="view_list", labelText="To-do 2", isActive = false },
                { key = "To-do 3", value = "To-do 3", icon="view_list", labelText="To-do 3", isActive = false },
                { key = "To-do 4", value = "To-do 4", icon="view_list", labelText="To-do 4", isActive = false },
                { key = "To-do 5", value = "To-do 5", icon="view_list", labelText="To-do 5", isActive = false },
                { key = "LineSeparator" },
                { key = "To-do 6", value = "To-do 6", icon="view_list", labelText="To-do 6", isActive = false },
                { key = "To-do 7", value = "To-do 7", icon="view_list", labelText="To-do 7", isActive = false },
                { key = "To-do 8", value = "To-do 8", icon="view_list", labelText="To-do 8", isActive = false },
                { key = "To-do 9", value = "To-do 9", icon="view_list", labelText="To-do 9", isActive = false },
                { key = "To-do 10", value = "To-do 10", icon="view_list", labelText="To-do 10", isActive = false },
                { key = "LineSeparator" },
                { key = "To-do 11", value = "To-do 11", icon="view_list", labelText="To-do 11", isActive = false },
                { key = "To-do 12", value = "To-do 12", icon="view_list", labelText="To-do 12", isActive = false },
            },
        })
        -- add some buttons to the menu!

    end
    mui.newCircleButton({
        name = "slidepanel-button",
        text = "menu",
        radius = mui.getScaleVal(46),
        x = mui.getScaleVal(500),
        y = mui.getScaleVal(320),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 1, 1, 1, 1 },
        fillColor = { 0, 0.46, 1 },
        textAlign = "center",
        callBack = showSlidePanel -- do not like wheel picker on native device.
    })
### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `title` | The menu title |
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value chosen by user |
| `layer_1` | Layer of menu widget area |
| `layer_2` | Right side area that is shaded and clickable |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

For the *individual panel buttons* use:
### Properties for the buttons

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `layer_1` | Layer is transparent but clickable for button |
| `layer_2` | Background of button |
| `text` | Icon text from material font |
| `label` | Text content that sits to the right of the icon |
M.getChildWidgetProperty(parentWidgetName, propertyName, index)

***

### Toolbar - newToolbar(...)
Code snippet

    local buttonHeight = mui.getScaleVal(70)
    mui.newToolbar({
        name = "toolbar_demo",
        --width = mui.getScaleVal(500), -- defaults to display.contentWidth
        height = mui.getScaleVal(70),
        buttonHeight = buttonHeight,
        x = 0,
        y = (display.contentHeight - (buttonHeight * 0.5)),
        layout = "horizontal",
        labelFont = native.systemFont,
        color = { 0, 0.46, 1 },
        fillColor = { 0, 0.46, 1 },
        labelColor = { 1, 1, 1 },
        labelColorOff = { 0.41, 0.03, 0.49 },
        callBack = mui.actionForToolbarDemo,
        sliderColor = { 1, 1, 1 },
        list = {
            { key = "Home", value = "1", icon="home", labelText="Home", isActive = true },
            { key = "Newsroom", value = "2", icon="new_releases", labelText="News", isActive = false },
            { key = "Location", value = "3", icon="location_searching", labelText="Location", isActive = false },
            { key = "To-do", value = "4", icon="view_list", labelText="To-do", isActive = false },
            -- { key = "Viewer", value = "4", labelText="View", isActive = false } -- uncomment to see View as text
        }
    })

### Public Properties for the toolbar
| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value chosen by user |
| `layer_1` | Background |
| `layer_2` | The bar slider |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

### Public Properties for the buttons

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `layer_1` | Layer which is clickable |
| `text` | The icon text from material font |
| `label` | The text if used and if together with icon it will show beneath |

Get property by mui.getChildWidgetProperty("name_of_parent_widget", "property_name", <index_number>) and index_number starts at 1. "Home" from above would have the index value of 1.
