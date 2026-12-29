[Contents](../README.md) · [العربية](../Arabic/Responsive.md)

# 14 · Grids and reusable widgets

Use widget to define a reusable component. grid fits columns based on minWidth and spacing. resizable enables resizing. anchor keeps Clear near a corner.

## Example

```rift
// Resize the window. The grid fits as many 145 px buttons as it can.
let choice = "None"
style tile {
    height = 52
    radius = 13
    color = #26283C
    border = 1
    borderColor = #41445B
    hoverColor = #ACEAD8
    hoverTextColor = #142D2B
    transition = 0.18
    animation = "rise"
}
widget tool(name, wait = 0) {
    button name {
        style = tile
        delay = wait
        onClick { choice = name }
    }
}
window "Toolbox" {
    size = 560, 410
    resizable = true
    text "Tools" { fontSize = 28 }
    text "Selected    {choice}" { color = #ABAACE }
    grid {
        minWidth = 145
        spacing = 10
        tool("Pencil")
        tool("Brush", 0.05)
        tool("Fill", 0.10)
        tool("Shape", 0.15)
        tool("Text", 0.20)
        tool("Eraser", 0.25)
    }
    button "Clear" {
        anchor = "bottomRight"
        position = 24, 24
        size = 112, 40
        animation = "pop"
        onClick { choice = "None" }
    }
}
```

## Expected result

The column count changes as you resize the window.

## Try it

Increase minWidth to 220. Fewer tiles fit side by side.

---

Previous ← [Position and alignment](Layout.md) · Next → [Two windows, one score](TwoWindows.md)
