[الفهرس](../README.md) · [English](../English/Studio.md)

# 19 · المحرر وتتبع الأخطاء

افتح مجلداً واحفظ الملف. استخدم Snippets لإدراج قالب في ملف فارغ. تساعد Preview في مراجعة التخطيط. شغّل عبر F5 لاختبار الأحداث. اختر Debug أو F6 لهذا المثال ثم Step أو F10 وراقب points في Variables.

## مثال

```rift
// Click Debug, then Step. Watch points change from 2 to 5 to 10.
let points = 2
let bonus = 3
points += bonus
points = points * 2
print("Score {points}")

window "Score" {
    size = 360, 220
    text "Points  {points}" { fontSize = 24 }
    button "Add bonus" {
        onClick {
            points += bonus
            print("Score {points}")
        }
    }
}
```

## النتيجة المتوقعة

تتغير القيمة من 2 إلى 5 إلى 10. بعد الوصول للنافذة يضيف Add bonus ثلاث نقاط.

## جرّب بنفسك

ضع bonus بقيمة 4. توقّع 12 قبل الضغط.

---

السابق ← [عرض النص العربي](Arabic-Text.md) · التالي → [تصدير تطبيق ويندوز](Export.md)
