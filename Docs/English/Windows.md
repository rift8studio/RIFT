[Contents](../README.md) · [العربية](../Arabic/Windows.md)

# 10 · Frameless windows

Set titleBar to false to hide the Windows title strip. windowRadius rounds the outer window. Keep a way to exit. This example uses Esc.

## Example

```rift
// No title, no controls. Drag an empty area. Esc closes this window.
window "Minimal" {
    titleBar = false
    windowRadius = 32
    closeButton = false
    minimizeButton = false
    size = 340, 180
    padding = 32
    text "Hello, RIFT" { fontSize = 24 }
    text "Press Esc to close." { color = #C0ACFF }
}
```

## Expected result

A small rounded window displays two lines.

## Try it

Set windowRadius to 0 and compare the corners.

---

Previous ← [Structures and error handling](Advanced.md) · Next → [Button size and events](Buttons.md)
