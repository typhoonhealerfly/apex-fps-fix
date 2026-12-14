<p align="center"><a href="README.md">English</a> · <a href="README.es.md">Español</a> · <b>العربية</b> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a></p>

<div dir="rtl">

<div align="center">

<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Apex FPS Fix — أداة مجانية لزيادة FPS وتحسين إعدادات Apex Legends على Windows">
</a>

<h1>Apex FPS Fix — زيادة FPS وتحسين إعدادات Apex Legends مجانًا</h1>

<p>
<b>Apex FPS Fix</b> أداة مجانية ومفتوحة المصدر <b>لزيادة FPS وتحسين إعدادات Apex Legends</b> على Windows 10 و11، <b>تعالج هبوط FPS والتقطيع (stutter)</b> عبر ضبط ملف <b>videoconfig.txt</b> و<b>خيارات التشغيل (launch options)</b> وبعض إعدادات Windows.<br>
ثم <b>تقفل ملف الإعدادات حتى لا تعيد تحديثات المواسم ضبطه</b>. كل تغيير يُعرض عليك قبل تطبيقه، وتُحفظ له نسخة احتياطية، ويمكن التراجع عنه بنقرة واحدة. برخصة MIT، بلا حساب وبلا إعلانات.
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases"><img src="https://img.shields.io/github/downloads/typhoonhealerfly/apex-fps-fix/total?style=flat-square&labelColor=171717&color=262626&label=downloads" alt="إجمالي تنزيلات Apex FPS Fix"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-262626?style=flat-square&labelColor=171717" alt="رخصة MIT"></a>
<img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-262626?style=flat-square&labelColor=171717" alt="Windows 10 وWindows 11">
</p>

<p>
</p>

<p>
<a href="https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest">الإصدارات</a> ·
<a href="#features">الميزات</a> ·
<a href="#download-and-install">التثبيت</a> ·
<a href="#anti-cheat-and-safety">مكافحة الغش</a> ·
<a href="#faq">الأسئلة الشائعة</a>
</p>

<img src="assets/gifs/apply-fps-fixes.gif" width="92%" alt="عرض توضيحي لـ Apex FPS Fix: النقر على Apply 9 fixes، فتُطبَّق إصلاحات Apex Legends واحدًا تلو الآخر، ثم يعيد Undo الإعدادات القديمة">

</div>

---

<a id="at-a-glance"></a>
## نظرة سريعة

| | |
|---|---|
| **ما هو** | أداة لزيادة FPS وتحسين الإعدادات مصممة خصيصًا لـ Apex Legends فقط |
| **السعر** | مجاني. لا نسخة مدفوعة، ولا حساب، ولا إعلانات |
| **الرخصة** | MIT، مفتوح المصدر |
| **الأنظمة** | Windows 10 و11 (64 بت)؛ Apex Legends من EA app أو Steam |
| **البيانات** | لا قياس عن بُعد (telemetry). الطلب الشبكي الوحيد هو التحقق من التحديثات عبر GitHub Releases، ويمكنك إيقافه |
| **الميزات الرئيسية** | 9 إصلاحات بنقرة واحدة مع تقدير قبل/بعد، ومحرر `videoconfig.txt` مع قفل للقراءة فقط، وخيارات تشغيل تناسب معدل تحديث شاشتك، واختبار أداء في Firing Range مع قياس 1% low، ونسخ احتياطية واستعادة بنقرة واحدة |
| **ما يغيّره / ما لا يلمسه أبدًا** | يغيّر `videoconfig.txt`، وخيارات التشغيل التي تلصقها، وخطة الطاقة في Windows، وتسجيلات Game Bar، وجدولة GPU، وذاكرة التظليل المؤقتة لـ DirectX (shader cache). لا يحقن أي شيفرة، ولا يقرأ ذاكرة اللعبة، ولا يعترض DirectX (hook)، ولا يعدّل ملفات اللعبة أبدًا |
| **مكافحة الغش** | تستخدم Apex Legends نظام Easy Anti-Cheat؛ ولا شيء في هذا التطبيق يلمس عملية اللعبة. لا يمكن لأي أداة من طرف ثالث أن تعد بأي شيء نيابةً عن EA أو Respawn |
| **بديل لـ** | أدلة YouTube / Reddit اليدوية، وRazer Cortex، وHone |

<a id="contents"></a>
## المحتويات

- [ماذا يفعل](#what-it-does)
- [الميزات](#features)
- [التنزيل والتثبيت](#download-and-install)
- [البدء السريع](#quick-start)
- [مقارنة بالأدلة وأدوات التسريع الأخرى](#comparison-with-guides-and-other-boosters)
- [حالات الاستخدام](#use-cases)
- [مكافحة الغش والأمان](#anti-cheat-and-safety)
- [النسخ الاحتياطي والاستعادة](#backup-and-restore)
- [الأسئلة الشائعة](#faq)
- [خارطة الطريق](#roadmap)
- [المساهمة](#contributing)
- [الرخصة وإخلاء المسؤولية](#license-and-disclaimer)

<a id="what-it-does"></a>
## ماذا يفعل

معظم أدلة زيادة FPS في Apex Legends تختصر في الخطوات القليلة نفسها: تعديل `videoconfig.txt`، وضبط خيارَي تشغيل أو ثلاثة، وتغيير بعض إعدادات Windows، ثم إعادة كل ذلك بعد تحديث الموسم التالي. يقوم Apex FPS Fix بهذه الخطوات بدلًا منك ويعرض بالضبط ما غيّره.

- **مخصص لـ Apex Legends.** يقرأ ملف `videoconfig.txt` الحالي لديك، وبطاقة الرسوميات (GPU) وذاكرة VRAM والشاشة، ويوصي بقيم تناسب جهازك، لا بإعداد عام جاهز.
- **شفاف.** تُعرض كل قيمة بصيغة *الحالية ← الموصى بها* قبل كتابة أي شيء. لا شيء مخفي خلف زر "تسريع".
- **قابل للتراجع.** تُحفظ نسخة احتياطية قبل كل تغيير. ولا تُحذف أبدًا إعداداتك الأصلية من أول تشغيل.
- **مجاني ومفتوح المصدر.** رخصة MIT، بلا حساب، وبلا إعلانات، وبلا قياس عن بُعد.

على جهاز الاختبار المستخدم في لقطات الشاشة (RTX 3070، وRyzen 7 5800X3D، وشاشة 240 Hz، ودقة 1080p، في Firing Range) ارتفع المتوسط من **162 إلى 214 FPS** وارتفع 1% low من **88 إلى 139 FPS**. تعتمد نتيجتك على عتادك وعلى ما كانت عليه إعداداتك من قبل.

<a id="features"></a>
## الميزات

<table>
<tr>
<td width="50%" valign="top">

### إصلاحات بنقرة واحدة مع تقدير قبل وبعد
تعرض شاشة Fixes (الإصلاحات) 9 إصلاحات مرتبة حسب التأثير: المعالجة على جميع أنوية المعالج (`mat_queue_mode 2`)، وإيقاف الدقة التكيفية، وخفض الظلال والإضاءة الحجمية، وميزانية نسيج تناسب ذاكرة VRAM لديك، وذاكرة تظليل مؤقتة جديدة لـ DirectX، وحد أقصى لـ FPS يناسب معدل تحديث شاشتك، و3 إعدادات في Windows. ألغِ تحديد أي شيء تريد إبقاءه، ثم انقر **Apply** (تطبيق).

</td>
<td width="50%"><img src="assets/screenshots/apex-fps-fixes.png" width="100%" alt="شاشة الإصلاحات في Apex FPS Fix: يمكن لـ 9 إصلاحات أن تضيف 52 FPS، والمتوسط من 162 إلى 214 FPS و1% low من 88 إلى 139 FPS في Apex Legends"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-videoconfig-settings.png" width="100%" alt="محرر videoconfig.txt في Apex يعرض القيم الحالية والموصى بها وقفلًا للقراءة فقط حتى لا تعيد التحديثات ضبط الإعدادات"></td>
<td width="50%" valign="top">

### محرر videoconfig.txt مع قفل للقراءة فقط
شاهد كل سطر متغيّر في `videoconfig.txt` جنبًا إلى جنب: القيمة الحالية، والقيمة الموصى بها، وما تفعله بكلمات بسيطة. يجعل **Lock file** (قفل الملف) الملف للقراءة فقط حتى لا يستطيع تحديث الموسم الكتابة فوقه، وهذا هو السبب المعتاد لعودة إعدادات Apex إلى الوضع الافتراضي بعد التحديث. ألغِ القفل قبل أن تغيّر إعدادات الرسوميات داخل اللعبة.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### خيارات تشغيل تناسب شاشتك
يكتشف Apex FPS Fix معدل تحديث شاشتك ويُعدّ لك خيارات التشغيل: `+fps_max 237 -novid` على شاشة 240 Hz (معدل التحديث ناقص 3، وهو ما يعمل جيدًا مع NVIDIA Reflex). الخيارات الاختيارية مثل `-fullscreen` أو `-preload` مشروحة، و`-high` موسوم بأنه غير مستحسن. انسخ السطر والصقه في EA app أو Steam.

</td>
<td width="50%"><img src="assets/screenshots/apex-launch-options.png" width="100%" alt="أفضل خيارات تشغيل Apex Legends: +fps_max 237 و-novid لشاشة 240 Hz، مع مكان لصقها في EA app وSteam"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/fps-benchmark.gif" width="100%" alt="اختبار أداء FPS في Apex Legends داخل Firing Range: يُرسم خط FPS بعد الإصلاحات على مدى 60 ثانية ويتغير متوسط FPS من 162 إلى 214"></td>
<td width="50%" valign="top">

### اختبار أداء مدمج
العب 60 ثانية في Firing Range قبل الإصلاحات وبعدها. يسجّل Apex FPS Fix أزمنة الإطارات من Windows باستخدام PresentMon ويعرض متوسط FPS و1% low وزمن الإطار على رسم بياني واحد، فترى بنفسك هل ساعد التغيير على جهازك بدلًا من أن تثق بفيديو.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### نسخ احتياطية واستعادة بنقرة واحدة
تُحفظ نسخة احتياطية من ملف الإعدادات وخيارات التشغيل وإعدادات Windows قبل كل تغيير، إضافةً إلى نسخة أسبوعية وإعداداتك الأصلية من أول تشغيل. اختر نسخة احتياطية، وشاهد ما الذي سيعود كما كان، ثم انقر **Restore** (استعادة).

</td>
<td width="50%"><img src="assets/screenshots/apex-settings-backup-restore.png" width="100%" alt="النسخ الاحتياطية في Apex FPS Fix: استعادة إعدادات Apex Legends وملف videoconfig.txt وخيارات التشغيل من نسخة احتياطية"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/apex-fps-fix-settings.png" width="100%" alt="إعدادات Apex FPS Fix: مجلد اللعبة المكتشف والشاشة وGPU وCPU، وتنبيه إعادة الضبط بعد التحديث، وقفل ملف الإعدادات"></td>
<td width="50%" valign="top">

### الإعدادات
يُكتشف مجلد اللعبة والمشغّل (launcher) والشاشة وGPU وCPU تلقائيًا. يمكنك تفعيل تنبيه عندما يعيد تحديثٌ ضبط إعداداتك، وإبقاء ملف الإعدادات مقفلًا، وإنشاء نسخ احتياطية أسبوعية، واستعادة إعداداتك الأصلية عند إلغاء التثبيت.

</td>
</tr>
</table>

<a id="download-and-install"></a>
## التنزيل والتثبيت

| | الحزمة | الرابط / الأمر |
|---|---|---|
| **Windows 10 / 11** (64 بت) | مثبّت `.exe` | [ApexFPSFix-Setup-1.0.0-x64.exe](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-Setup-1.0.0-x64.exe) |
| | نسخة محمولة `.zip` | [ApexFPSFix-1.0.0-portable-x64.zip](https://github.com/typhoonhealerfly/apex-fps-fix/releases/latest/download/ApexFPSFix-1.0.0-portable-x64.zip) |
| | winget | `winget install ApexFPSFix.ApexFPSFix` |
| | Scoop | `scoop bucket add extras && scoop install apex-fps-fix` |

**المتطلبات:** Windows 10 أو 11 (64 بت)، وApex Legends مثبتة عبر EA app أو Steam. الحجم نحو 9 MB. تُطلب صلاحيات المسؤول مرة واحدة فقط، ولإعداد جدولة GPU وحده (ويسري بعد إعادة التشغيل).

> الإصدارات موقّعة وتأتي مع مجاميع تحقق SHA-256. نزّل فقط من [GitHub Releases](https://github.com/typhoonhealerfly/apex-fps-fix/releases).

<a id="quick-start"></a>
## البدء السريع

1. **أغلق Apex Legends** وافتح Apex FPS Fix. سيعثر على اللعبة وعلى ملف إعداداتك بنفسه.
2. **راجع الإصلاحات** في شاشة Fixes (الإصلاحات) وانقر **Apply 9 fixes** (تطبيق 9 إصلاحات). تُحفظ نسخة احتياطية أولًا.
3. **الصق خيارات التشغيل** من شاشة Launch options (خيارات التشغيل) في EA app أو Steam، ثم شغّل اللعبة.

اختياري: شغّل اختبار الأداء في Firing Range قبل الخطوة 2 ومرة أخرى بعد الخطوة 3 لترى الفرق على جهازك.

<a id="comparison-with-guides-and-other-boosters"></a>
## مقارنة بالأدلة وأدوات التسريع الأخرى

| | **Apex FPS Fix** | الأدلة اليدوية (YouTube، Reddit) | "أدوات تسريع FPS" المدفوعة | Razer Cortex | Hone |
|---|:---:|:---:|:---:|:---:|:---:|
| السعر | **مجاني (MIT)** | مجاني | دفعة واحدة أو اشتراك | مجاني | فئة مجانية وخطة مدفوعة |
| مصمم لـ Apex Legends | نعم | نعم | عام في الغالب | لا، أداة تسريع ألعاب عامة | إعدادات جاهزة لبعض الألعاب |
| يعدّل `videoconfig.txt` | نعم، قيمة بقيمة | يدويًا | يختلف | لا | يختلف |
| يعرض كل تغيير قبل تطبيقه | نعم | أنت من يجري كل تغيير بنفسك | نادرًا | جزئيًا | جزئيًا |
| نسخ احتياطي واستعادة بنقرة واحدة | نعم | نسخ يدوي | يختلف | جزئيًا | جزئيًا |
| قفل للقراءة فقط ضد إعادة الضبط بعد التحديثات | نعم | يدويًا | نادرًا | لا | ليس على حد علمنا |
| اختبار أداء قبل وبعد | نعم | لا | يختلف | عدّاد FPS | جزئيًا |
| مفتوح المصدر | نعم | لا ينطبق | نادرًا | لا | لا |

الأدلة اليدوية طريقة جيدة لفهم ما يفعله كل إعداد، وApex FPS Fix يتبع النصائح نفسها؛ كل ما في الأمر أنه يوفّر الوقت ويحتفظ بنسخة احتياطية. أما Razer Cortex وHone فأدوات أوسع تغطي ألعابًا كثيرة وWindows عمومًا؛ بينما يتعامل Apex FPS Fix مع لعبة واحدة بتفصيل أكبر.

<sub>استنادًا إلى المعلومات المتاحة للعموم حتى الإصدار v1.0.0، ونرحب بالتصحيحات. المنتجات تتغير كثيرًا. إن كان هنا شيء غير صحيح، يُرجى [فتح issue](https://github.com/typhoonhealerfly/apex-fps-fix/issues). العلامات التجارية مملوكة لأصحابها.</sub>

<a id="use-cases"></a>
## حالات الاستخدام

### إصلاح هبوط FPS في Apex Legends أثناء القتال
يأتي هبوط FPS أثناء القتال عادةً من الظلال والإضاءة الحجمية والدقة التكيفية. تخفّض شاشة Fixes (الإصلاحات) الإعدادات المكلفة منها وتُبقي بقية إعداداتك كما هي. ويُظهر رقم 1% low في اختبار الأداء هل أصبح الهبوط أقل.

### إصلاح التقطيع (stutter) في Apex
التقطيع عند تحميل مناطق جديدة سببه غالبًا ميزانية نسيج أكبر من ذاكرة VRAM لديك أو ذاكرة تظليل مؤقتة قديمة. يضبط Apex FPS Fix قيمة `stream_memory` لتناسب بطاقتك ويمسح ذاكرة التظليل المؤقتة لـ DirectX. تكون المباراة الأولى بعد ذلك أقل سلاسة قليلًا ريثما تُعاد بناء ملفات التظليل (shaders).

### عودة إعدادات Apex إلى الوضع الافتراضي بعد كل تحديث
كثيرًا ما تستبدل تحديثات المواسم ملف `videoconfig.txt`. اقفل الملف (للقراءة فقط) وفعّل *Warn me when a patch resets my settings* (نبّهني عندما يعيد تحديثٌ ضبط إعداداتي). وإن حدثت إعادة الضبط رغم ذلك، فاستعد آخر نسخة احتياطية بنقرة واحدة.

### Apex Legends على جهاز ضعيف أو حاسوب محمول
على بطاقة رسوميات بذاكرة 4 GB أو على حاسوب محمول، تكون إصلاحات ميزانية النسيج والظلال هي الأهم. يختار التطبيق قيمًا تناسب ذاكرة VRAM لديك، ويخبرك اختبار الأداء هل ساعد التغيير. لا يمكنه أن يجعل بطاقة الرسوميات أسرع مما هي عليه؛ بل يزيل الإعدادات التي تكلّف كثيرًا بينما يبقى المظهر تقريبًا كما هو.

### أفضل خيارات تشغيل Apex لشاشات 144 Hz و240 Hz
استخدم `+fps_max` مضبوطًا على معدل التحديث ناقص 3 (`141` على 144 Hz، و`162` على 165 Hz، و`237` على 240 Hz) مع `-novid`. معظم خيارات التشغيل الأخرى الواردة في الأدلة القديمة لا تفعل شيئًا في الإصدارات الحالية أو قد تسبب مشكلات.

<a id="anti-cheat-and-safety"></a>
## مكافحة الغش والأمان

تستخدم Apex Legends نظام Easy Anti-Cheat. لا يفعل Apex FPS Fix إلا ما يمكنك فعله يدويًا في قوائم اللعبة وفي ملفات الإعدادات وفي إعدادات Windows:

| ما يفعله | ما لا يفعله أبدًا |
|---|---|
| تعديل `videoconfig.txt`، وهو الملف نفسه الذي تكتب فيه قائمة الفيديو داخل اللعبة | حقن شيفرة أو تحميل ملفات DLL داخل اللعبة |
| جعل ذلك الملف للقراءة فقط | قراءة ذاكرة اللعبة أو الكتابة فيها |
| إعطاؤك خيارات تشغيل لتلصقها في EA app أو Steam | اعتراض DirectX (hook) أو رسم طبقة (overlay) فوق اللعبة |
| تغيير خطة الطاقة في Windows وتسجيلات Game Bar وجدولة GPU | تعديل ملفات اللعبة أو عملية اللعبة أو Easy Anti-Cheat |
| مسح ذاكرة التظليل المؤقتة لـ DirectX | إرسال مدخلات إلى اللعبة أو أتمتة أي شيء داخل المباراة |
| قراءة أزمنة الإطارات من Windows (PresentMon) أثناء اختبار الأداء | العمل أثناء لعبك، إلا إذا بدأت اختبار أداء |

لا شيء يلمس عملية اللعبة. ومع ذلك، لا يمكن لأي أداة من طرف ثالث أن تعد بأي شيء نيابةً عن EA أو Respawn، وهذه الأداة لا تعد بذلك أيضًا. وإذا تغيّرت قواعدهم، فاتّبع قواعدهم.

<a id="backup-and-restore"></a>
## النسخ الاحتياطي والاستعادة

<img src="assets/gifs/restore-backup.gif" width="92%" alt="استعادة إعدادات Apex Legends من نسخة احتياطية: تعود القيم في videoconfig.txt وخيارات التشغيل وإعدادات Windows إلى الحالة المحفوظة">

- تُحفظ نسخة احتياطية **قبل كل تغيير**: ملف الإعدادات، وخيارات التشغيل، وإعدادات Windows التي لمسها التطبيق.
- تُحتفظ **بنسخة احتياطية أسبوعية** لمدة 8 أسابيع. ولا تُحذف أبدًا **إعداداتك الأصلية** من أول تشغيل.
- عند الاستعادة تُحفظ الحالة الحالية أولًا كنسخة احتياطية جديدة، لذا يمكن التراجع عن الاستعادة أيضًا.
- النسخ الاحتياطية ملفات عادية في `%LOCALAPPDATA%\ApexFPSFix\backups`. ويمكنك نسخ `videoconfig.txt` وإعادته يدويًا إن أردت.
- عند تفعيل *Restore original settings on uninstall* (استعادة الإعدادات الأصلية عند إلغاء التثبيت)، يعيد إلغاء التثبيت كل شيء كما كان.

<a id="faq"></a>
## الأسئلة الشائعة

<details>
<summary><b>هل Apex FPS Fix مجاني؟</b></summary>

نعم. إنه مجاني ومفتوح المصدر برخصة MIT. لا توجد نسخة مدفوعة، ولا حساب، ولا إعلانات.
</details>

<details>
<summary><b>هل يمكن أن أتعرض للحظر (ban) بسبب استخدام Apex FPS Fix؟</b></summary>

لا يمكن لأي أداة أن تعد بذلك نيابةً عن EA أو Respawn، لكن Apex FPS Fix لا يفعل إلا ما يمكنك فعله يدويًا. فهو يغيّر ملف الإعدادات الخاص باللعبة نفسها، ويعطيك خيارات تشغيل، ويغيّر بعض إعدادات Windows. لا شيء يلمس عملية اللعبة، ولا يوجد أي حقن أو وصول إلى الذاكرة. راجع [مكافحة الغش والأمان](#anti-cheat-and-safety).
</details>

<details>
<summary><b>لماذا تعيد Apex Legends ضبط إعداداتي بعد التحديث؟</b></summary>

تستبدل تحديثات المواسم أحيانًا ملف `videoconfig.txt` بالقيم الافتراضية. فعّل **Lock file** (قفل الملف) لجعله للقراءة فقط حتى لا يستطيع التحديث الكتابة فوقه. ألغِ القفل قبل أن تغيّر إعدادات الرسوميات داخل اللعبة، وإلا فلن تُحفظ تلك التغييرات.
</details>

<details>
<summary><b>أين يوجد ملف videoconfig.txt الخاص بـ Apex Legends؟</b></summary>

`%USERPROFILE%\Saved Games\Respawn\Apex\local\videoconfig.txt`. المسار نفسه في EA app وSteam. يعثر عليه Apex FPS Fix تلقائيًا ويمكنه فتحه لك.
</details>

<details>
<summary><b>ما أفضل خيارات تشغيل Apex Legends؟</b></summary>

`+fps_max` مضبوطًا على معدل التحديث ناقص 3 (مثلًا `+fps_max 237` على 240 Hz)، و`-novid` لتخطي فيديو المقدمة. أما `-fullscreen` و`-refresh` و`-preload` فلا تفيد إلا في حالات محددة. و`-high` نادرًا ما يفيد وقد يسبب التقطيع.
</details>

<details>
<summary><b>هل سيصلح التقطيع وهبوط FPS؟</b></summary>

نعم، إذا كان سببهما الإعدادات: فهو يعالج الظلال، والإضاءة الحجمية، والدقة التكيفية، وميزانية النسيج، وذاكرة التظليل المؤقتة، وخطة الطاقة. لكنه لا يستطيع إصلاح تأخر الخادم (server lag)، أو ارتفاع الحرارة، أو امتلاء القرص، أو تعريف (driver) معطوب. شغّل اختبار الأداء قبل وبعد لترى ما الذي تغيّر على جهازك.
</details>

<details>
<summary><b>هل يفيد على جهاز ضعيف أو حاسوب محمول؟</b></summary>

نعم، وغالبًا أكثر مما يفيد على جهاز سريع، لأن إعدادات ميزانية النسيج والظلال تكلّف أكثر على بطاقات الرسوميات الأصغر. على الحواسيب المحمولة، صِل الشاحن: فعند العمل على البطارية يحدّ Windows من أداء GPU مهما كانت الإعدادات التي تستخدمها.
</details>

<details>
<summary><b>كيف أتراجع عن كل شيء؟</b></summary>

افتح **Backups** (النسخ الاحتياطية)، واختر *Original settings* (الإعدادات الأصلية)، ثم انقر **Restore** (استعادة). أو ألغِ التثبيت مع تفعيل *Restore original settings on uninstall*. راجع [النسخ الاحتياطي والاستعادة](#backup-and-restore).
</details>

<details>
<summary><b>هل يعمل مع Steam وEA app؟</b></summary>

نعم. ملف الإعدادات نفسه في كليهما. وتُعرض خيارات التشغيل كنص تلصقه في أي مشغّل تستخدمه.
</details>

<details>
<summary><b>هل يرسل Apex FPS Fix أي بيانات؟</b></summary>

لا. لا يوجد قياس عن بُعد (telemetry). الطلب الشبكي الوحيد هو التحقق من التحديثات عبر GitHub Releases، ويمكنك إيقافه من Settings (الإعدادات).
</details>

<a id="roadmap"></a>
## خارطة الطريق

- [x] شاشة الإصلاحات مع تقدير قبل وبعد
- [x] محرر `videoconfig.txt` مع قفل للقراءة فقط
- [x] خيارات تشغيل تناسب معدل تحديث شاشتك
- [x] اختبار أداء في Firing Range (PresentMon)
- [x] نسخ احتياطية، ونسخ احتياطية أسبوعية، واستعادة بنقرة واحدة
- [ ] ملفات تعريف للحاسوب المحمول على البطارية وعند توصيله بالشاحن
- [ ] كتابة خيارات تشغيل Steam مباشرةً عندما يكون Steam مغلقًا
- [ ] ترجمات إلى الإسبانية والبرتغالية والألمانية

ضع الأفكار والتصويتات في [Discussions](https://github.com/typhoonhealerfly/apex-fps-fix/discussions).

<a id="built-with"></a>
## مبني باستخدام

<p>
<img src="https://img.shields.io/badge/Rust-core-262626?style=flat-square&labelColor=171717&logo=rust&logoColor=f0f0f0" alt="Rust">
<img src="https://img.shields.io/badge/Tauri-2-262626?style=flat-square&labelColor=171717&logo=tauri&logoColor=f0f0f0" alt="Tauri">
<img src="https://img.shields.io/badge/TypeScript-UI-262626?style=flat-square&labelColor=171717&logo=typescript&logoColor=f0f0f0" alt="TypeScript">
<img src="https://img.shields.io/badge/PresentMon-frame%20times-262626?style=flat-square&labelColor=171717" alt="PresentMon">
</p>

توجد شيفرة واجهة المستخدم المصدرية في [`design/`](design/DESIGN.md). وكل لقطة شاشة وصورة GIF في ملف README هذا مُولَّدة منها.

<a id="contributing"></a>
## المساهمة



<a href="https://github.com/typhoonhealerfly/apex-fps-fix/graphs/contributors"><img src="https://contrib.rocks/image?repo=typhoonhealerfly/apex-fps-fix" alt="المساهمون في Apex FPS Fix"></a>

### سجل النجوم

<a href="https://star-history.com/#typhoonhealerfly/apex-fps-fix&Date">
  <img src="https://api.star-history.com/svg?repos=typhoonhealerfly/apex-fps-fix&type=Date&theme=dark" alt="رسم بياني لسجل نجوم Apex FPS Fix" width="600">
</a>

<a id="license-and-disclaimer"></a>
## الرخصة وإخلاء المسؤولية

يُصدر Apex FPS Fix بموجب [رخصة MIT](LICENSE). وهو مقدَّم كما هو؛ وتستخدمه على مسؤوليتك الخاصة. احتفظ بنسخة احتياطية من كل ما يهمك، والتزم بشروط خدمة اللعبة.

غير تابع لشركة Electronic Arts Inc. أو Respawn Entertainment ولا يحظى بتأييد أيّ منهما. Apex Legends علامة تجارية لشركة Electronic Arts Inc.

---

<div align="center">

**إذا ساعدك Apex FPS Fix، فامنح المستودع نجمة حتى يجده لاعبون آخرون.**

<sub>كلمات مفتاحية: زيادة FPS في Apex Legends · حل مشكلة هبوط الفريمات في ابكس · إصلاح التقطيع في Apex · ملف videoconfig.txt في Apex · حل مشكلة رجوع إعدادات Apex بعد التحديث · أفضل خيارات تشغيل Apex · Apex Legends على جهاز ضعيف · أداة مجانية لتحسين إعدادات Apex على Windows · Apex FPS boost · Apex stutter fix</sub>

</div>

</div>
