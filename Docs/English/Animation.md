[Contents](../README.md) · [العربية](../Arabic/Animation.md)

# 17 · Drawing and animation

A theme groups colors. Inside the panel, rect, circle and line draw shapes. Animation selects the effect and duration controls its length in seconds. Run with F5 to see movement.

## Example

```rift
const style = { background = #151521 accent = #9570FF text = #F3EEFF radius = 12 }
let status = "Pick a shape"
window "Animation" {
    theme = style
    size = 500, 440
    text status { fontSize = 25 }
    row {
        button "Square" { size = 180, 44 animation = "scale" duration = 0.6 shadow = 4 onClick { status = "Square" } }
        button "Circle" { glow = 8 hoverColor = #4286FF onClick { status = "Circle" } }
    }
    panel "Canvas" {
        size = 450, 210
        rect { position = 45, 74 size = 90, 90 rotation = 45 animation = "rotate" duration = 1.4 gradient = #3F9BEF }
        circle { position = 225, 70 size = 100, 100 color = #44DCC5 animation = "fade" duration = 1.2 }
        line { position = 335, 64 size = 70, 100 thickness = 4 }
    }
    column { badge "RIFT" }
}
```

## Expected result

The panel shows three shapes. The buttons update the heading.

## Try it

Change the rectangle duration from 1.4 to 3 for a slower rotation.

---

Previous ← [Styles and themes](Styling.md) · Next → [Arabic text](Arabic-Text.md)
