[الفهرس](../README.md) · [English](../English/Responsive.md)

# 14 · الشبكات والمكونات المتكررة

عرّف مكوناً قابلاً للتكرار عبر widget. توزّع grid الأعمدة حسب minWidth والمسافات. تسمح resizable بتغيير المقاس وتثبّت anchor زر Clear قرب الزاوية.

## مثال

```rift
// Resize the window. The grid fits as many 145 px buttons as it can.
let choice = "None"
style tile {
    height = 52
    radius = 13
    color = #26283C
    border = 1
    borderColor = #41445B
    hoverColor = #ACEAD8
    hoverTextColor = #142D2B
    transition = 0.18
    animation = "rise"
}
widget tool(name, wait = 0) {
    button name {
        style = tile
        delay = wait
        onClick { choice = name }
    }
}
window "Toolbox" {
    size = 560, 410
    resizable = true
    text "Tools" { fontSize = 28 }
    text "Selected    {choice}" { color = #ABAACE }
    grid {
        minWidth = 145
        spacing = 10
        tool("Pencil")
        tool("Brush", 0.05)
        tool("Fill", 0.10)
        tool("Shape", 0.15)
        tool("Text", 0.20)
        tool("Eraser", 0.25)
    }
    button "Clear" {
        anchor = "bottomRight"
        position = 24, 24
        size = 112, 40
        animation = "pop"
        onClick { choice = "None" }
    }
}
```

## النتيجة المتوقعة

يتغير عدد الأعمدة عند توسيع النافذة وتصغيرها.

## جرّب بنفسك

ارفع minWidth إلى 220 ليقل عدد العناصر المتجاورة.

---

السابق ← [الموضع والمحاذاة](Layout.md) · التالي → [نافذتان ونتيجة مشتركة](TwoWindows.md)
