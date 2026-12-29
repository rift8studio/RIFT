[الفهرس](../README.md) · [English](../English/Windows.md)

# 10 · النوافذ والحواف

لإخفاء شريط العنوان الأبيض عيّن titleBar إلى false. تتحكم windowRadius باستدارة النافذة الخارجية. وفّر طريقة للإغلاق مثل Esc في المثال.

## مثال

```rift
// No title, no controls. Drag an empty area. Esc closes this window.
window "Minimal" {
    titleBar = false
    windowRadius = 32
    closeButton = false
    minimizeButton = false
    size = 340, 180
    padding = 32
    text "Hello, RIFT" { fontSize = 24 }
    text "Press Esc to close." { color = #C0ACFF }
}
```

## النتيجة المتوقعة

تظهر نافذة صغيرة بحواف مستديرة وسطرين.

## جرّب بنفسك

ضع 0 بدلاً من 32 وقارن الزوايا.

---

السابق ← [الهياكل ومعالجة الأخطاء](Advanced.md) · التالي → [قياس الأزرار والأحداث](Buttons.md)
