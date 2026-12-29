[Contents](../README.md) · [العربية](../Arabic/Operators.md)

# 04 · Operators

Multiplication and division precede addition and subtraction. Parentheses change the order. Use `=` to assign, `==` to test equality and `!=` to test inequality. Combine tests with `and` or `or`. A comparison returns a boolean.

## Example

```rift
let width = 400 - 20 * 2
width += 10
print(width)
print(width >= 300 and width < 400)
```

## Expected result

370 then true. The shorthand adds 10 to width.

## Try it

Try `(400 - 20) * 2`. Expect 770 then false.

---

Previous ← [Variables, let and const](Variables.md) · Next → [Decisions with if](Conditions.md)
