[Contents](../README.md) · [العربية](../Arabic/Styling.md)

# 16 · Styles and themes

Use a shared style for consistent button sizes. Set color for the resting state and hoverColor for the pointer. transition controls the change in seconds.

## Example

```rift
style primary {
    height = 46
    radius = 14
    color = #8053FF
    hoverColor = #5637CC
    transition = 0.2
}
window "Style" {
    background = #161620
    button "Save" { style = primary }
    button "Apply" { style = primary }
}
```

## Expected result

Both buttons share the same style.

## Try it

Set radius to 0. Both buttons gain square corners.

---

Previous ← [Two windows, one score](TwoWindows.md) · Next → [Drawing and animation](Animation.md)
