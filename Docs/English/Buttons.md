[Contents](../README.md) · [العربية](../Arabic/Buttons.md)

# 11 · Button size and events

A button groups its appearance and actions. Width and height control size in pixels. radius rounds the button. onClick runs once per click. A function inside the window can update its counter.

## Example

```rift
window "Counter" {
    size = 420, 250
    let clicks = 0
    func add() { clicks++ }
    text "Clicks {clicks}"
    button "Add" {
        width = 180
        height = 44
        radius = 12
        color = #8053FF
        onClick { add() }
    }
    button "Reset" { clicks = 0 }
}
```

## Expected result

Three clicks show Clicks 3. Reset returns to zero.

## Try it

Change width to `"75%"` to use a share of the available width.

---

Previous ← [Frameless windows](Windows.md) · Next → [Controls and binding](Components.md)
