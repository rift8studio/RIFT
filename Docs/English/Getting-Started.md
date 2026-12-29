[Contents](../README.md) · [العربية](../Arabic/Getting-Started.md)

# 01 · Your first window

RIFT draws Windows desktop interfaces with Dear ImGui. This guide follows the 0.27.0 preview. You can read along before installing. The public installer is in preparation. The repository ZIP contains documentation and artwork.

If you already have RIFT Studio, open a new empty folder, create `main.rift`, paste the code, save with Ctrl+S and run with F5. Use a fresh file or replace its entire contents for each lesson.

## Example

```rift
window "Hello" {
    size = 400, 220
    text "My first app"
}
```

## Expected result

A window titled Hello displays My first app. The numbers set width then height in pixels.

## Try it

Change 400 to 600 and run again. The window should be wider.

---

Next → [How to read a script](Syntax.md)
