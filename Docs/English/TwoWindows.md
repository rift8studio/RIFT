[Contents](../README.md) · [العربية](../Arabic/TwoWindows.md)

# 15 · Two windows, one score

Group windows with windows. Declare score before the group to share it. A local declaration inside a window belongs to that window.

## Example

```rift
// F5 opens both windows. Change one and watch the other.
let score = 0
windows {
    window "Score controls" {
        size = 340, 245
        position = 80, 140
        let note = "Controller"
        text note { color = #B6A5FD }
        text "Score  {score}" { fontSize = 26 }
        row {
            spacing = 10
            button "Add point" { weight = 2 onClick { score++ } }
            button "Reset" { color = #353650 onClick { score = 0 } }
        }
        slider "Score" { bind = score min = 0 max = 100 }
    }
    window "Live result" {
        size = 340, 245
        position = 460, 140
        let note = "Live result"
        background = #122226
        accent = #56CEBE
        text note { color = #8BE4D4 }
        text "{score} points" { fontSize = 26 }
        progress "" { bind = score max = 100 }
        button "Take one back" {
            color = #206860
            enabled = score > 0
            onClick { score-- }
        }
    }
}
```

## Expected result

Changing the slider updates the score in both windows.

## Try it

Replace score++ with score += 2. Confirm a two-point increase.

---

Previous ← [Grids and reusable widgets](Responsive.md) · Next → [Styles and themes](Styling.md)
