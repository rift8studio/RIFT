[الفهرس](../README.md) · [English](../English/Variables.md)

# 03 · المتغيرات و let و const

المتغير اسم لقيمة تستخدمها لاحقاً. في `let score = 2` تعني let إنشاء متغير، وscore اسمه، و2 قيمته الأولى. تستنتج اللغة النوع تلقائياً. لتغيير القيمة اكتب الاسم وحده دون تكرار let. تمنع `const` إعادة إسناد قيمة جديدة للاسم.

لتحديد النوع بنفسك استخدم `int` للصحيح و`float` للعشري و`string` للنص و`bool` للصواب أو الخطأ و`color` للون السداسي. داخل النص تضع الأقواس المعقوفة قيمة المتغير مكان اسمه.

## مثال

```rift
let score = 2
const bonus = 5
string player = "Sam"
int lives = 3
float speed = 1.5
bool ready = true
color ink = #8053FF
score = score + bonus
print("{player} scored {score}")
```

## النتيجة المتوقعة

تظهر العبارة `Sam scored 7`.

## جرّب بنفسك

ابدأ بقيمة 10 لتصبح النتيجة 15.

---

السابق ← [كيف تقرأ البرنامج؟](Syntax.md) · التالي → [العمليات والمقارنات](Operators.md)
