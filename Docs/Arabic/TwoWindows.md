[الفهرس](../README.md) · [English](../English/TwoWindows.md)

# 15 · نافذتان ونتيجة مشتركة

اجمع النوافذ داخل windows. عرّف score قبل المجموعة لتشارك قيمته. المتغير المحلي داخل نافذة يخص تلك النافذة.

## مثال

```rift
// F5 opens both windows. Change one and watch the other.
let score = 0
windows {
    window "Score controls" {
        size = 340, 245
        position = 80, 140
        let note = "Controller"
        text note { color = #B6A5FD }
        text "Score  {score}" { fontSize = 26 }
        row {
            spacing = 10
            button "Add point" { weight = 2 onClick { score++ } }
            button "Reset" { color = #353650 onClick { score = 0 } }
        }
        slider "Score" { bind = score min = 0 max = 100 }
    }
    window "Live result" {
        size = 340, 245
        position = 460, 140
        let note = "Live result"
        background = #122226
        accent = #56CEBE
        text note { color = #8BE4D4 }
        text "{score} points" { fontSize = 26 }
        progress "" { bind = score max = 100 }
        button "Take one back" {
            color = #206860
            enabled = score > 0
            onClick { score-- }
        }
    }
}
```

## النتيجة المتوقعة

تحريك الشريط يحدّث النتيجة في النافذتين.

## جرّب بنفسك

استبدل score++ بالعبارة score += 2 وتحقق من زيادة نقطتين.

---

السابق ← [الشبكات والمكونات المتكررة](Responsive.md) · التالي → [التنسيق والثيمات](Styling.md)
