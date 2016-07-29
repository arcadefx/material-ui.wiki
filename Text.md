Page contains widgets that are available in the library including example code and properties.

### Text based on Corona newText - newText(...)
Code snippet

    textOptions = {
        y = tw,
        x = ((options.width - tw) * 0.5),
        name = options.name .. "header-text",
        text = (options.title or "Hello!"),
        align = (options.titleAlign or "center"),
        width = options.width,
        font = (options.titleFont or native.systemFontBold),
        fontSize = (options.titleFontSize or M.getScaleVal(30)),
        fillColor = (options.titleFontColor or { 1, 1, 1, 1 }),
    }
    M.newText(textOptions)

### Properties
n/a as it uses the newText properties from Corona's newText.

Get property by `mui.getWidgetProperty("name_of_widget", "property_name")`

***

### Embossed Text based on Corona newEmbossedText - newText(...)
Code snippet

    textOptions = {
        y = tw,
        x = ((options.width - tw) * 0.5),
        name = options.name .. "header-text",
        text = (options.title or "Hello!"),
        align = (options.titleAlign or "center"),
        width = options.width,
        font = (options.titleFont or native.systemFontBold),
        fontSize = (options.titleFontSize or M.getScaleVal(30)),
        fillColor = (options.titleFontColor or { 1, 1, 1, 1 }),
    }
    M.newEmbossedText(textOptions)

### Properties
n/a as it uses the newEmbossedText properties from Corona's newEmbossedText.
