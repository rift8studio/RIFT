[Contents](../README.md) · [العربية](../Arabic/Conditions.md)

# 05 · Decisions with if

An if block runs when a test is true. Otherwise the else block runs. The boundary matters when enabling a button or showing a warning.

## Example

```rift
let battery = 20
if battery <= 20 {
    print("Low")
} else {
    print("Ready")
}
```

## Expected result

Low includes exactly 20.

## Try it

Try 21 for Ready, then 19 for Low.

---

Previous ← [Operators](Operators.md) · Next → [Repeat, while and for](Loops.md)
