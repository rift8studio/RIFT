[الفهرس](../README.md) · [English](../English/Buttons.md)

# 11 · قياس الأزرار والأحداث

يجمع الزر خصائصه وأفعاله. يحدد width وheight مقاسه بالبكسل وتضبط radius حوافه. تعمل onClick عند النقر. تستطيع تعريف دالة داخل النافذة لتعديل العدّاد.

## مثال

```rift
window "Counter" {
    size = 420, 250
    let clicks = 0
    func add() { clicks++ }
    text "Clicks {clicks}"
    button "Add" {
        width = 180
        height = 44
        radius = 12
        color = #8053FF
        onClick { add() }
    }
    button "Reset" { clicks = 0 }
}
```

## النتيجة المتوقعة

ثلاث ضغطات تعرض Clicks 3. يعيد Reset القيمة للصفر.

## جرّب بنفسك

غيّر العرض إلى `"75%"` ليشغل نسبة من العرض المتاح.

---

السابق ← [النوافذ والحواف](Windows.md) · التالي → [العناصر وربط البيانات](Components.md)
