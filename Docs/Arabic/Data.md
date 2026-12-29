[الفهرس](../README.md) · [English](../English/Data.md)

# 08 · الكائنات وحفظ البيانات

اجمع القيم المرتبطة في كائن واقرأ الحقول بالنقطة. يحفظ المثال البيانات في ملف JSON ويقرأها. شغّله في مشروع تجريبي لأنه يكتب ملف guide-demo.json. تجنّب وضع بيانات سرية.

## مثال

```rift
let player = { name = "Sam" points = 8 }
player.points += 2
save("guide-demo.json", player)
let saved = load("guide-demo.json")
print(saved.points)
```

## النتيجة المتوقعة

تظهر القيمة المسترجعة 10.

## جرّب بنفسك

اطبع saved.name لتظهر Sam.

---

السابق ← [الدوال](Functions.md) · التالي → [الهياكل ومعالجة الأخطاء](Advanced.md)
