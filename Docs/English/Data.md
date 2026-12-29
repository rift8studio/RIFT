[Contents](../README.md) · [العربية](../Arabic/Data.md)

# 08 · Records and saved data

Group related values in a record. Read fields with a dot. This example uses save and load to keep a small JSON file. Run it in a test project because it writes guide-demo.json. Keep secrets out of example data.

## Example

```rift
let player = { name = "Sam" points = 8 }
player.points += 2
save("guide-demo.json", player)
let saved = load("guide-demo.json")
print(saved.points)
```

## Expected result

The restored score is 10.

## Try it

Print saved.name to see Sam.

---

Previous ← [Reusable functions](Functions.md) · Next → [Structures and error handling](Advanced.md)
