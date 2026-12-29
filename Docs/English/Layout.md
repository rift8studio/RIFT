[Contents](../README.md) · [العربية](../Arabic/Layout.md)

# 13 · Position and alignment

sameLine places the next control beside the previous one. spacer reserves a gap. align moves the control and textAlign positions its label. Use x and y for a fixed location.

## Example

```rift
window "Placement" {
    size = 480, 370
    let status = "Choose an action"
    text status { align = "center" }
    spacer { height = 8 }
    button "Save" {
        size = 140, 42
        onClick { status = "Saved" }
    }
    sameLine
    button "Cancel" {
        width = 105
        height = 42
        color = #393949
        onClick { status = "Cancelled" }
    }
    button "Left label" {
        align = "right"
        textAlign = "left"
        width = 220
        padding = 20
        onDoubleClick { status = "Double click" }
    }
    button "At x 55 and y 235" {
        x = 55
        y = 235
        size = 230, 50
        onClick { status = "Fixed position" }
    }
}
```

## Expected result

Save and Cancel share a line.

## Try it

Remove sameLine and compare the placement.

---

Previous ← [Controls and binding](Components.md) · Next → [Grids and reusable widgets](Responsive.md)
