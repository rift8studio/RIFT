[الفهرس](../README.md) · [English](../English/Advanced.md)

# 09 · الهياكل ومعالجة الأخطاء

تجمع struct حقولاً بأنواع محددة. تسمي enum الخيارات الممكنة. تختار switch الفرع المطابق أو default. تحدّد القائمة المتداخلة الصف والعمود. تنقل try خطأ وقت التنفيذ إلى catch.

## مثال

```rift
enum Screen { Home, Preferences }
struct Person { string name int points }
func doubleScore(n): int { return n * 2 }

let user = Person("Fahd", 18)
let board = [[0, 0], [0, 0]]
board[0][1] = doubleScore(user.points)
let page = Screen.Home
switch page {
    case Screen.Home { print(user.name) }
    default { print("Preferences") }
}
print(board[0][1])
print(join(split("one,two,three", ","), " / "))
try {
    print(sqrt(-1))
} catch problem {
    print("Caught a math error")
}
```

## النتيجة المتوقعة

تظهر Fahd و36 والكلمات المدمجة ورسالة الخطأ الحسابي الذي عالجه البرنامج.

## جرّب بنفسك

اختر Screen.Preferences للصفحة لتظهر Preferences أولاً.

---

السابق ← [الكائنات وحفظ البيانات](Data.md) · التالي → [النوافذ والحواف](Windows.md)
