[Contents](../README.md) · [العربية](../Arabic/Variables.md)

# 03 · Variables, let and const

A variable gives a value a name. In `let score = 2`, let declares a variable, score names it and 2 supplies the initial value. RIFT infers the type. Use the name alone to change it later. A constant declared with `const` cannot be reassigned.

Choose `int` for whole numbers, `float` for decimals, `string` for text, `bool` for true or false and `color` for a hexadecimal color. Inside a string, braces insert a value.

## Example

```rift
let score = 2
const bonus = 5
string player = "Sam"
int lives = 3
float speed = 1.5
bool ready = true
color ink = #8053FF
score = score + bonus
print("{player} scored {score}")
```

## Expected result

`Sam scored 7`

## Try it

Start score at 10. Expect 15.

---

Previous ← [How to read a script](Syntax.md) · Next → [Operators](Operators.md)
