[Contents](../README.md) · [العربية](../Arabic/Arabic-Text.md)

# 18 · Arabic text

Save the script as UTF-8. Use rtl for Arabic labels. Test on Windows. Arabic input and direction in some controls remain partial in this preview.

## Example

```rift
window "RIFT" {
    size = 455, 335
    rtl = true
    let count = 0
    text "هلا فيك في ريفت" { fontSize = 28 }
    text "عدد الضغطات {count}"
    button "زيد واحد" { height = 48 count++ }
    button "ابدأ من جديد" { color = #383653 count = 0 }
}
```

## Expected result

The greeting and counter use Arabic labels.

## Try it

Click the increment button twice and reset. Expect zero.

---

Previous ← [Drawing and animation](Animation.md) · Next → [RIFT Studio and debugging](Studio.md)
