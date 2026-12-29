[الفهرس](../README.md) · [English](../English/Components.md)

# 12 · العناصر وربط البيانات

تربط bind العنصر بمتغير. يعدّل input نصاً وcheckbox قيمة منطقية وslider رقماً. يعرض progress الرقم نفسه. تستجيب onChange للتغيير ويعدّل picker اللون.

## مثال

```rift
let name = "Fahd"
let enabled = true
let percent = 55
let ink = #886BEE
let tab = "Design"
let key = "F2"
let set = ["UI"]
window "Components" {
    size = 540, 680
    tabs "Pages" { items = ["Design", "Code"] bind = tab }
    input "Name" { bind = name hint = "Your name" }
    checkbox "Show preview" { bind = enabled }
    slider "Amount" { bind = percent onChange { print(percent) } }
    progress "" { bind = percent color = ink }
    picker "Accent" { bind = ink }
    multiCombo "Tools" { bind = set items = ["UI", "Code", "Sound"] }
    keybind "Shortcut" { bind = key }
    separator
    text "Hello {name} / {tab}" { color = ink visible = enabled }
    popup "Details" {
        text "The current value is {percent}"
        spinner { size = 26, 26 }
    }
    tooltip "Click to open"
}
```

## النتيجة المتوقعة

يتغير الشريط بتحريك Amount ويتغير الترحيب عند تعديل Name.

## جرّب بنفسك

أزل علامة Show preview ليختفي الترحيب.

---

السابق ← [قياس الأزرار والأحداث](Buttons.md) · التالي → [الموضع والمحاذاة](Layout.md)
