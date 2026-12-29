[الفهرس](../README.md) · [English](../English/Export.md)

# 20 · تصدير تطبيق ويندوز

افتح نافذة أوامر CMD جديدة في مجلد تملك صلاحية الكتابة فيه. نفّذ كل سطر وحده. استخدم اسماً جديداً للمشروع. أغلق التطبيق بعد أمر run. يوفّر المحرر أيضاً Export ثم Build single EXE.

## نافذة الأوامر

```bat
rift --version
rift doctor
rift new MyApp
rift --check MyApp
rift run MyApp
rift build MyApp
MyApp\dist\MyApp.exe --verify
```

## النتيجة المتوقعة

افتح مجلد dist داخل MyApp. إذا اختلف الاسم استخدم الاسم الفعلي. يفحص --verify السكربتات المضمّنة دون فتح الواجهة.

## جرّب بنفسك

جرّب الملف على جهاز ويندوز آخر. راجع الصور والخطوط قبل المشاركة وأبقِ الأسرار خارج المشروع.

---

السابق ← [المحرر وتتبع الأخطاء](Studio.md) · التالي → [حل المشاكل الشائعة](Troubleshooting.md)
