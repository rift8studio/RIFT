[الفهرس](../README.md) · [English](../English/Styling.md)

# 16 · التنسيق والثيمات

استخدم style مشتركاً لتوحيد أحجام الأزرار. تحدد color اللون العادي وhoverColor لون التحويم. تتحكم transition بمدة التغير بالثواني.

## مثال

```rift
style primary {
    height = 46
    radius = 14
    color = #8053FF
    hoverColor = #5637CC
    transition = 0.2
}
window "Style" {
    background = #161620
    button "Save" { style = primary }
    button "Apply" { style = primary }
}
```

## النتيجة المتوقعة

يحمل الزران التنسيق نفسه.

## جرّب بنفسك

ضع radius بقيمة 0 لتصبح زوايا الزرين حادة.

---

السابق ← [نافذتان ونتيجة مشتركة](TwoWindows.md) · التالي → [الرسم والحركة](Animation.md)
