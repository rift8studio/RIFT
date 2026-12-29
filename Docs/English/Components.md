[Contents](../README.md) · [العربية](../Arabic/Components.md)

# 12 · Controls and binding

Bind connects a control to a variable. Input edits text, a checkbox edits a boolean and a slider edits a number. Progress displays the same number. onChange responds to edits. The picker updates the accent color.

## Example

```rift
let name = "Fahd"
let enabled = true
let percent = 55
let ink = #886BEE
let tab = "Design"
let key = "F2"
let set = ["UI"]
window "Components" {
    size = 540, 680
    tabs "Pages" { items = ["Design", "Code"] bind = tab }
    input "Name" { bind = name hint = "Your name" }
    checkbox "Show preview" { bind = enabled }
    slider "Amount" { bind = percent onChange { print(percent) } }
    progress "" { bind = percent color = ink }
    picker "Accent" { bind = ink }
    multiCombo "Tools" { bind = set items = ["UI", "Code", "Sound"] }
    keybind "Shortcut" { bind = key }
    separator
    text "Hello {name} / {tab}" { color = ink visible = enabled }
    popup "Details" {
        text "The current value is {percent}"
        spinner { size = 26, 26 }
    }
    tooltip "Click to open"
}
```

## Expected result

Moving Amount updates the bar. Editing Name changes the greeting.

## Try it

Clear Show preview. The greeting should disappear.

---

Previous ← [Button size and events](Buttons.md) · Next → [Position and alignment](Layout.md)
