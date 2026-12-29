[الفهرس](../README.md) · [English](../English/Loops.md)

# 06 · التكرار والقوائم

استخدم repeat لعدد ثابت وwhile لشرط يتغير. احرص على أن يصبح الشرط خاطئاً حتى تنتهي الحلقة. تمر for على عناصر القائمة. يبدأ الفهرس من صفر. تتخطى continue العنصر وتخرج break من الحلقة.

## مثال

```rift
let n = 0
repeat 2 { n++ }
while n > 0 {
    print(n)
    n -= 1
}
let names = ["Home", "Draft", "Help"]
for name in names {
    if name == "Draft" { continue }
    print(name)
}
```

## النتيجة المتوقعة

تظهر 2 ثم 1 ثم Home ثم Help على أسطر منفصلة.

## جرّب بنفسك

أضف `print(names[0])` في النهاية لتظهر Home.

---

السابق ← [اتخاذ القرار باستخدام if](Conditions.md) · التالي → [الدوال](Functions.md)
