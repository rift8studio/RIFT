[Contents](../README.md) · [العربية](../Arabic/Syntax.md)

# 02 · How to read a script

Read top to bottom. Braces `{ }` group instructions. Indentation shows what belongs inside the group. Double quotes mark text. Parentheses pass input to a function. A line comment starts with `//`. Use straight quotes and English punctuation.

## Example

```rift
// Print twice
repeat 2 {
    print("Hello")
}
```

## Expected result

Output shows Hello on two lines. Scripts with only print produce console output. You can also run them with `rift main.rift` in the file’s folder.

## Try it

Replace 2 with 3. Expect three lines.

---

Previous ← [Your first window](Getting-Started.md) · Next → [Variables, let and const](Variables.md)
