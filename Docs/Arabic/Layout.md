[الفهرس](../README.md) · [English](../English/Layout.md)

# 13 · الموضع والمحاذاة

يضع sameLine العنصر التالي بجوار السابق. يحجز spacer مسافة. تحرّك align العنصر وتحدد textAlign موضع النص داخله. استخدم x وy للموضع الثابت.

## مثال

```rift
window "Placement" {
    size = 480, 370
    let status = "Choose an action"
    text status { align = "center" }
    spacer { height = 8 }
    button "Save" {
        size = 140, 42
        onClick { status = "Saved" }
    }
    sameLine
    button "Cancel" {
        width = 105
        height = 42
        color = #393949
        onClick { status = "Cancelled" }
    }
    button "Left label" {
        align = "right"
        textAlign = "left"
        width = 220
        padding = 20
        onDoubleClick { status = "Double click" }
    }
    button "At x 55 and y 235" {
        x = 55
        y = 235
        size = 230, 50
        onClick { status = "Fixed position" }
    }
}
```

## النتيجة المتوقعة

يظهر Save وCancel على سطر واحد.

## جرّب بنفسك

احذف sameLine ولاحظ انتقال الزر للسطر التالي.

---

السابق ← [العناصر وربط البيانات](Components.md) · التالي → [الشبكات والمكونات المتكررة](Responsive.md)
