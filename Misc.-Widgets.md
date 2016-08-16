Page contains widgets that are available in the library including example code and properties.

### Progress Bar - newProgressBar(...)
Code snippet

    -- create and animate the intial value (1% is always required due to scaling method)
    mui.newProgressBar({
        name = "progressbar_demo",
        width = mui.getScaleVal(290),
        height = mui.getScaleVal(8),
        x = mui.getScaleVal(650),
        y = mui.getScaleVal(400),
        foregroundColor = { 0, 0.78, 1, 1 },
        backgroundColor = { 0.82, 0.95, 0.98, 0.8 },
        startPercent = 20,
        barType = "determinate",
        iterations = 1,
        labelText = "Determinate progress",
        labelFont = native.systemFont,
        labelFontSize = mui.getScaleVal(24),
        labelColor = {  0.4, 0.4, 0.4, 1 },
        labelAlign = "left",
        callBack = mui.postProgressCallBack,
        --repeatCallBack = <your method here>,
        hideBackdropWhenDone = false
    })

    -- show how to increase progress bar by percent using a timer or method after the above creation
    local function increaseMyProgressBar()
        print("increaseMyProgressBar")
        mui.increaseProgressBar( "progressbar_demo", 80 )
    end
    timer.performWithDelay(3000, increaseMyProgressBar, 1)
    -- increaseMyProgressBar() -- will be queued if already processing an increase

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |
| `layer_1` | The background of the bar |
| `layer_2` | The bar that gets increased/decreased (meter)  |
| `label` | The progress text, not used at this time.  |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Table view - newTableView(...)
Code snippet

    mui.newTableView({
        name = "tableview_demo",
        width = mui.getScaleVal(300),
        height = mui.getScaleVal(300),
        top = mui.getScaleVal(40),
        left = display.contentWidth - mui.getScaleVal(315),
        font = native.systemFont,
        textColor = { 0, 0, 0, 1 },
        lineColor = { 1, 1, 1, 1 },
        lineHeight = mui.getScaleVal(4),
        rowColor = { default={1,1,1}, over={1,0.5,0,0.2} },
        rowHeight = mui.getScaleVal(60),
        -- rowAnimation = false, -- turn on rowAnimation
        noLines = false,
        callBackTouch = mui.onRowTouchDemo,
        callBackRender = mui.onRowRenderDemo,
        scrollListener = mui.scrollListener,  -- needed if using buttons, etc within the row!
        list = { -- if 'key' use it for 'id' in the table row
            { key = "Row1", text = "Row 1", value = "1", isCategory = false },
            { key = "Row2", text = "Row 2", value = "2", isCategory = false },
            { key = "Row3", text = "Row 3", value = "3", isCategory = false },
            { key = "Row4", text = "Row 4", value = "4", isCategory = false },
            -- below are rows with different colors
            -- set "noLines" to true above to omit line border
            -- { key = "Row5", text = "Row 5", value = "5", isCategory = false, fillColor = { 0.67, 0.98, 0.65, 0.2 } },
            -- { key = "Row6", text = "Row 6", value = "6", isCategory = false, fillColor = { 1, 0, 0, 0.2 }  },
        },
        categoryColor = { default={0.8,0.8,0.8,0.8} },
        categoryLineColor = { 1, 1, 1, 0 },
        touchpointColor = { 0.4, 0.4, 0.4 },
    })

### Public Properties

| Property        | Short Description  |
| ------------- | -----|
| `object`| Base object to move the widget by coordinate x, y|
| `value` | value set by user |

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### On Boarding - See onboard.lua for more information.
