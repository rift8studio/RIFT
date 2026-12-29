# RIFT 0.28.0 Alpha for Windows x64

Build Dear ImGui desktop apps with RIFT and its editor, RIFT Studio. This experimental build includes smarter binding suggestions and a richer preview for Controls.rift.

1. From the release assets, download the Windows installer and compare its SHA-256 digest with the accompanying checksum. The installer is unsigned.
2. Close RIFT apps, run the installer, then open a new terminal. Run `rift --version` and `rift doctor`.
3. In Studio, open **Examples → Controls.rift**. Switch tabs and select tools in Preview. Press F5 to try shortcuts in the running app.

For a first project, run each command in order. Close the app before building.

~~~bat
rift new MyApp
rift run MyApp
rift build MyApp
~~~

Find your application in `MyApp\dist`. Exported scripts are readable. Keep secrets out of your project. Only run trusted scripts. Native rendering may differ from Preview.

## التجربة على ويندوز

حمّل المثبّت من مرفقات الإصدار وتحقّق من بصمته. النسخة تجريبية وغير موقّعة رقميًا. بعد التثبيت افتح نافذة أوامر جديدة وشغّل `rift doctor`. من الأمثلة افتح Controls.rift وجرّب التبويبات والاختيار المتعدد. اضغط F5 لتشغيل التطبيق الفعلي. لا تضع أسرارًا في كود التطبيق لأن السكربتات المصدّرة قابلة للقراءة.

RIFT is free and proprietary. You may sell your applications without royalties to RIFT Studio under the included terms.

[Documentation](https://github.com/rift8studio/RIFT/tree/main/Docs) · [Examples](https://github.com/rift8studio/RIFT/tree/main/Examples) · [Feedback](https://github.com/rift8studio/RIFT/issues/new/choose) · [License](https://github.com/rift8studio/RIFT/blob/main/LICENSE.md)
