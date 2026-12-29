[الفهرس](../README.md) · [English](../English/Animation.md)

# 17 · الرسم والحركة

يجمع الثيم الألوان. داخل اللوحة ترسم rect وcircle وline مستطيلاً ودائرة وخطاً. تحدد animation الحركة وتحدد duration مدتها بالثواني. شغّل عبر F5 لرؤية الحركة.

## مثال

```rift
const style = { background = #151521 accent = #9570FF text = #F3EEFF radius = 12 }
let status = "Pick a shape"
window "Animation" {
    theme = style
    size = 500, 440
    text status { fontSize = 25 }
    row {
        button "Square" { size = 180, 44 animation = "scale" duration = 0.6 shadow = 4 onClick { status = "Square" } }
        button "Circle" { glow = 8 hoverColor = #4286FF onClick { status = "Circle" } }
    }
    panel "Canvas" {
        size = 450, 210
        rect { position = 45, 74 size = 90, 90 rotation = 45 animation = "rotate" duration = 1.4 gradient = #3F9BEF }
        circle { position = 225, 70 size = 100, 100 color = #44DCC5 animation = "fade" duration = 1.2 }
        line { position = 335, 64 size = 70, 100 thickness = 4 }
    }
    column { badge "RIFT" }
}
```

## النتيجة المتوقعة

تظهر ثلاثة أشكال ويغيّر الزران العنوان.

## جرّب بنفسك

غيّر مدة المستطيل من 1.4 إلى 3 لدوران أبطأ.

---

السابق ← [التنسيق والثيمات](Styling.md) · التالي → [عرض النص العربي](Arabic-Text.md)
