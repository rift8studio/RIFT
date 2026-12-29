[Contents](../README.md) · [العربية](../Arabic/Studio.md)

# 19 · RIFT Studio and debugging

Open a folder and save the file. Use Snippets to insert starter code into an empty file. Preview helps check layout. Run with F5 to test events. Choose Debug or F6 on this example, then use Step or F10 and watch points in Variables.

## Example

```rift
// Click Debug, then Step. Watch points change from 2 to 5 to 10.
let points = 2
let bonus = 3
points += bonus
points = points * 2
print("Score {points}")

window "Score" {
    size = 360, 220
    text "Points  {points}" { fontSize = 24 }
    button "Add bonus" {
        onClick {
            points += bonus
            print("Score {points}")
        }
    }
}
```

## Expected result

The value changes from 2 to 5 to 10. After execution reaches the window, Add bonus adds 3.

## Try it

Set bonus to 4. Expect 12 before clicking.

---

Previous ← [Arabic text](Arabic-Text.md) · Next → [Build a Windows application](Export.md)
