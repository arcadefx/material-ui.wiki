Page contains widgets that are available in the library including example code and properties.

### Date Picker - newDatePicker(...)
Code snippet

    local showDatePicker = function(event)
        mui.newDatePicker({
            name = "datepicker-demo",
            font = native.systemFont,
            fontSize = mui.getScaleVal(26),
            width = mui.getScaleVal(500),
            height = mui.getScaleVal(300),
            fontSize = mui.getScaleVal(30),
            fontColor = { 0.7, 0.7, 0.7, 1 }, -- non-select items
            fontColorSelected = { 0, 0, 0, 1 }, -- selected items
            columnColor = { 1, 1, 1, 1 }, -- background color for columns
            strokeColor = { 0.25, 0.75, 1, 1 }, -- the border color around widget
            gradientBorderShadowColor1 = { 1, 1, 1, 0.2 },
            gradientBorderShadowColor2 = { 1, 1, 1, 1 },
            fromYear = 1969,
            toYear = 2020,
            startMonth = 11,
            startDay = 15,
            startYear = 2015,
            cancelButtonText = "Cancel",
            cancelButtonTextColor = { 1, 1, 1, 1 },
            cancelButtonFillColor = { 0.25, 0.75, 1, 1 },
            submitButtonText = "Set",
            submitButtonFillColor = { 0.25, 0.75, 1, 1 },
            submitButtonTextColor = { 1, 1, 1, 1 },
            callBack = mui.datePickerCallBack,
        })
    end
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
        callBack = showDatePicker
    })

### Public Properties
| Property        | Short Description  |
| ------------- | -----|
| `value` | value input by user and returned as a table {day=,month=,year=} |

***

### Time Picker - newTimePicker(...)
Code snippet

    -- time picker example
    local showTimePicker = function(event)
        mui.newTimePicker({
            name = "timepicker-demo",
            font = native.systemFont,
            width = mui.getScaleVal(400),
            height = mui.getScaleVal(300),
            fontSize = mui.getScaleVal(30),
            fontColor = { 0.7, 0.7, 0.7, 1 }, -- non-select items
            fontColorSelected = { 0, 0, 0, 1 }, -- selected items
            columnColor = { 1, 1, 1, 1 }, -- background color for columns
            strokeColor = { 0.25, 0.75, 1, 1 }, -- the border color around widget
            gradientBorderShadowColor1 = { 1, 1, 1, 0.2 },
            gradientBorderShadowColor2 = { 1, 1, 1, 1 },
            startHour = 11,
            startMinute = 15,
            startAMPM = "am",
            cancelButtonText = "Cancel",
            cancelButtonTextColor = { 1, 1, 1, 1 },
            cancelButtonFillColor = { 0.25, 0.75, 1, 1 },
            submitButtonText = "Set",
            submitButtonFillColor = { 0.25, 0.75, 1, 1 },
            submitButtonTextColor = { 1, 1, 1, 1 },
            callBack = mui.timePickerCallBack,
        })
    end
    mui.newCircleButton({
        name = "bueler-button",
        text = "access_time",
        radius = mui.getScaleVal(46),
        x = mui.getScaleVal(500),
        y = mui.getScaleVal(220),
        font = "MaterialIcons-Regular.ttf",
        textColor = { 1, 1, 1, 1 },
        fillColor = { 0, 0.46, 1 },
        textAlign = "center",
        callBack = showTimePicker -- do not like wheel picker on native device.
    })


### Public Properties
| Property        | Short Description  |
| ------------- | -----|
| `value` | value input by user and returned as a table {hour=,minute=,ampm=} |

