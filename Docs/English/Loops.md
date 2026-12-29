[Contents](../README.md) · [العربية](../Arabic/Loops.md)

# 06 · Repeat, while and for

Use repeat for a fixed count and while for a changing condition. Make sure the condition eventually becomes false. A for loop visits list items. The first index is zero. Use continue to skip an item and break to exit the loop.

## Example

```rift
let n = 0
repeat 2 { n++ }
while n > 0 {
    print(n)
    n -= 1
}
let names = ["Home", "Draft", "Help"]
for name in names {
    if name == "Draft" { continue }
    print(name)
}
```

## Expected result

2, 1, Home, Help on separate lines.

## Try it

Append `print(names[0])`. Expect Home.

---

Previous ← [Decisions with if](Conditions.md) · Next → [Reusable functions](Functions.md)
