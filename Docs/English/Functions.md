[Contents](../README.md) · [العربية](../Arabic/Functions.md)

# 07 · Reusable functions

Define a named calculation with func. The names inside parentheses are parameters. A call supplies their values in order. Return sends the result to the caller.

## Example

```rift
func innerWidth(total, margin) {
    return total - margin * 2
}
print(innerWidth(500, 25))
```

## Expected result

450 pixels remain after both margins.

## Try it

Change the margin to 50 for a result of 400.

---

Previous ← [Repeat, while and for](Loops.md) · Next → [Records and saved data](Data.md)
