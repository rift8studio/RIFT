[Contents](../README.md) · [العربية](../Arabic/Advanced.md)

# 09 · Structures and error handling

A struct groups typed fields. An enum names possible choices. Switch selects a matching case or the default. The nested list uses row and column indices. A try block can pass a runtime error to catch.

## Example

```rift
enum Screen { Home, Preferences }
struct Person { string name int points }
func doubleScore(n): int { return n * 2 }

let user = Person("Fahd", 18)
let board = [[0, 0], [0, 0]]
board[0][1] = doubleScore(user.points)
let page = Screen.Home
switch page {
    case Screen.Home { print(user.name) }
    default { print("Preferences") }
}
print(board[0][1])
print(join(split("one,two,three", ","), " / "))
try {
    print(sqrt(-1))
} catch problem {
    print("Caught a math error")
}
```

## Expected result

The output includes Fahd, 36, the joined words and a handled math error.

## Try it

Try Screen.Preferences as the page. Expect Preferences first.

---

Previous ← [Records and saved data](Data.md) · Next → [Frameless windows](Windows.md)
