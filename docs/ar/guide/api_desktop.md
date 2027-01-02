<h1 align="center" padding="100">Local Network (API) Desktop Client 🖥</h1>

أدِر مهام هاتفك ويومياتك وعناصر المتجر من Windows أو Linux أو macOS. يتصل تطبيق سطح المكتب بخدمة LifeUp Cloud عبر الشبكة المحلية.

**ليس تطبيقًا مستقلًا.** يقرأ بيانات LifeUp غير المتصلة من هاتفك عبر الوصول إلى API.

## معاينة LifeUp Desktop 2.0 :id=desktop_preview

> [!NOTE]
> **الإصدار 2.0 لا يزال قيد التطوير ولم يصدر بعد.** يعمل مؤقّت التركيز على الكمبيوتر دون اتصال. تتطلب مزامنة البيانات وقراءتها الاتصال بالهاتف المقترن. في الإصدارات الأقدم، أجرِ تغييرات مثل إزالة شرط انتهاء تكرار المهمة على الهاتف.

من الإعدادات، اختر لغة النظام أو إحدى اللغات الـ 14 المتاحة. أعد تشغيل التطبيق لتطبيق التغيير.

مرّر أفقيًا لتصفّح الصور وانقر للتكبير. تظهر الواجهة في الأمثلة باللغة الإنجليزية.

<link rel="stylesheet" href="../_media/screenshots/desktop-2/gallery.css">

<div class="desktop-gallery" tabindex="0" style="--previous:'الصورة السابقة';--next:'الصورة التالية'">
  <figure>
    <img src="../_media/screenshots/desktop-2/en/tasks.png" alt="تجد القوائم والمهام والمواعيد النهائية والمكافآت على الشاشة الرئيسية.">
    <figcaption>تجد القوائم والمهام والمواعيد النهائية والمكافآت على الشاشة الرئيسية.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-use.png" alt="راجع التأثيرات قبل استخدام قسيمة اللعب على Steam.">
    <figcaption>راجع التأثيرات قبل استخدام قسيمة اللعب على Steam.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/steam-editor.png" alt="اجمع بين تشغيل Steam وعدّ تنازلي لمدة 30 دقيقة.">
    <figcaption>اجمع بين تشغيل Steam وعدّ تنازلي لمدة 30 دقيقة.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/feeling.png" alt="افتح تفاصيل أحد المشاعر لنسخه أو مشاركته على شكل بطاقة.">
    <figcaption>افتح تفاصيل أحد المشاعر لنسخه أو مشاركته على شكل بطاقة.</figcaption>
  </figure>
  <figure>
    <img src="../_media/screenshots/desktop-2/en/connection.png" alt="إذا تعذّر الاتصال التلقائي، أدخل عنوان IP للخدمة الظاهر في LifeUp Cloud.">
    <figcaption>إذا تعذّر الاتصال التلقائي، أدخل عنوان IP للخدمة الظاهر في LifeUp Cloud.</figcaption>
  </figure>
</div>

<small>Steam™ (Valve) — <a href="https://fontawesome.com/icons/steam?f=brands">Font Awesome Free 6.7.2</a> / Fonticons, Inc. / <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a> / SVG → PNG, #173e61</small>

### تشغيل Steam باستخدام قسيمة :id=desktop_effects

في **المتجر**، أنشئ قسيمة Steam أو عدّلها، ثم افتح علامة التبويب **تأثيرات سطح المكتب**. أضف إجراء فتح تطبيق، واختر تثبيت Steam على هذا الكمبيوتر، وأضف عدًّا تنازليًا لمدة `30` دقيقة. استخدم الأسهم لتغيير الترتيب. ينفّذ **الاختبار** الإجراء فعليًا، لذا يُفتح Steam على هذا الكمبيوتر، لكن القسيمة لا تُستهلك. ثم **احفظ** العنصر بالكامل، واشترِ واحدًا إذا احتجت. إذا أردت فتح Steam على الكمبيوتر فقط، فاترك تأثير URL على الهاتف دون إعداد.

1. في **المخزن**، اختر **استخدام** على القسيمة. يفتح ذلك نافذة تأكيد فقط من دون استهلاك القسيمة؛ وتظهر تأثيرات سطح المكتب للقراءة فقط.
2. راجع الكمية والتأثيرات، ثم انقر على **استخدام**. بعد أن يؤكد الهاتف استخدام العنصر، يُفتح Steam على الكمبيوتر ويبدأ العدّ التنازلي. عند انتهاء الوقت تسمع صوتًا وترى تذكيرًا. تبقى اللعبة مفتوحة.

الشراء وحده لا يشغّلها. تُنفَّذ التأثيرات مرة واحدة عند كل تأكيد للاستخدام على هذا الكمبيوتر، حتى لو استخدمت عدة قسائم دفعة واحدة. استخدامها على الهاتف أو كمبيوتر آخر لا يشغّل التأثيرات هنا. تظل تأثيرات الهاتف فعّالة، لذا تجنّب فتح عنوان URL نفسه مرتين.

حدّث LifeUp وLifeUp Cloud ليتمكن `item.profile_guard` من ربط الإعدادات المحلية بالملف الشخصي والعنصر الصحيحين. تظل الميزات الأساسية متاحة في الإصدارات الأقدم. العدّ التنازلي مستقل عن مؤقّت بومودورو على الهاتف. أبقِ LifeUp Desktop مفتوحًا حتى ينتهي العدّ.

يمكن لقسيمة الدراسة فتح تطبيق محلي أو صفحة HTTP(S) أو ملف أو مجلد أو ملاحظة في Obsidian عبر رابط تطبيق مدعوم. ويمكنك أيضًا عرض رسالة مخصّصة أو تشغيل اختصار في macOS أو إرسال طلب HTTP POST إلى خطاف ويب على عنوان الاسترجاع المحلي (loopback).

### بعد إنجاز المهمة :id=desktop_activity

راجع مستويات السمات أو تصفّح المتجر واشترِ عنصرًا. في **المشاعر**، يمكنك عرض الصور بحجمها الكامل أو تصدير السجلات بصيغة Markdown. تعرّف على ميزات تطبيق سطح المكتب في **الإعدادات**، بما فيها إجراء صريح يفتح المستودع العام للتخصيص بمساعدة الذكاء الاصطناعي وفق [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE)؛ ولا تُرسل بيانات اعتماد أو بيانات مستخدم. يعرض ملخص الإحصاءات نسبة إنجاز المهام ووقت التركيز للفترة المحددة، إضافةً إلى رسوم بيانية اختيارية للنشاط عند دعمها: أعمدة مكتوبة لمكاسب/خسائر EXP مع الصافي، ومخطط دائري لمصادر العناصر مع وسيلة إيضاح نصية للمكاسب وكميات استهلاك منفصلة. لا يتغير إجمالي الأيام عند تغيير الفترة. إذا لم تظهر البيانات، فتأكّد من اتصال الجهازين بشبكة Wi-Fi نفسها ومن تشغيل خدمة LifeUp Cloud.

<br/>

## التنزيل

جميع حزم سطح المكتب منشورة على [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases).

> [!WARNING]
> قبل استخدام سطح المكتب، تأكد أن LifeUp Cloud v2.0.0 أو أحدث.<br/>
> إذا كنت تستخدم build من GitHub Releases، حدّث LifeUp Cloud في `Settings` → `Labs`.<br/>
> إذا كنت تستخدم build من Google Play، يمكنك التحديث من [Google Play](https://play.google.com/store/apps/details?id=net.lifeupapp.lifeup.http) أو [LifeUp SDK Releases](https://github.com/Ayagikei/LifeUp-SDK/releases/latest).<br/>
> قد تمنع بعض المتصفحات تنزيل المثبّت بسبب سياسة الأمان. اختر **Keep/Allow** (الصياغة تختلف حسب المتصفح)، أو استخدم أداة تنزيل أخرى.

### منصات التثبيت

<!-- tabs:start -->

#### **Windows**

- `LifeUp Desktop.msi`

> [!TIP]
> **Windows SmartScreen**<br/>
> ملف MSI غير موقّع EV حاليًا، لذا قد يعرض Windows تحذير «تطبيق غير معروف».<br/>
> بعد التأكد أن الملف من إصدار GitHub الرسمي، اضغط **More info → Run anyway**.

#### **Linux**

- نزّل من [LifeUp Desktop Releases](https://github.com/Ayagikei/LifeUp-Desktop/releases) واستخدم `lifeup-desktop.deb`.

#### **macOS**

- Intel / x64: `LifeUp-Desktop-x64.dmg`
- Apple Silicon / ARM64: `LifeUp-Desktop-arm64.dmg`
- builds macOS لم تُختبر بالكامل بعد، وبعض الميزات مثل **Auto Connect** قد تكون غير متاحة.

> [!TIP]
> **macOS Gatekeeper / التوقيع**<br/>
> builds macOS الحالية غير notarized. قد ترى تحذير «مطوّر غير معروف».<br/>
> يمكنك فتح `.dmg`، نقل App إلى Applications، ثم النقر بزر الماوس الأيمن على App واختيار **Open**،<br/>
> أو اذهب إلى **System Settings → Privacy & Security** واضغط **Open Anyway**.<br/>
> راجع [دليل Apple الرسمي](https://support.apple.com/en-hk/guide/mac-help/mh40616/mac) للتفاصيل.

<!-- tabs:end -->

إذا كان الحزمة مفقودة مؤقتًا، حدّث لاحقًا. قد تكون أصول الإصدار ما زالت تُرفع.

<br/>

## كيفية الاستخدام

### الإعداد الأول

#### المتطلبات المسبقة

- يجب أن يكون الهاتف وسطح المكتب على نفس LAN (مثلًا، نفس Wi-Fi).
- <del>إذا كانت شبكتك معقدة، اختبر أولًا إن كان سطح المكتب يستطيع ping عنوان IP للهاتف.</del>
  - إصدارات سطح المكتب الأحدث تدعم اكتشاف IP الهاتف تلقائيًا، لذا غالبًا لا حاجة لهذا.

#### على الهاتف

1. حدّث LifeUp إلى أحدث إصدار.
2. في LifeUp، افتح `Settings` → `Labs`، ثم ثبّت **LifeUp Cloud**.
3. افتح LifeUp Cloud وامنح الأذونات المطلوبة:
   - إذن النافذة العائمة / الرسم فوق التطبيقات
   - إذن قراءة بيانات LifeUp
4. اضغط **Start Service** في LifeUp Cloud. عند انتهاء العد التنازلي، يصدر الكمبيوتر صوتًا ويعرض تذكيرًا.

**إعداد إضافي موصى به**

- نفّذ إعداد التوافق لكل من LifeUp وLifeUp Cloud، وعطّل تحسين البطارية لتقليل إيقاف التطبيق في الخلفية.
- إذا كنت تستخدم MIUI (Xiaomi/Redmi)، اسمح بـ **Display UI in background** لكلا التطبيقين.
- أبقِ LifeUp وLifeUp Cloud قيد التشغيل.

#### على سطح المكتب

1. ثبّت تطبيق سطح المكتب من حزمة الإصدار.
2. في إعدادات سطح المكتب، أدخل IP الخدمة المعروض في LifeUp Cloud.
   - في سطح المكتب v1.1.0+، جرّب **Auto Connect**.
3. إذا كان كل شيء مضبوطًا بشكل صحيح، يجب أن تتمكن من عرض بيانات LifeUp على سطح المكتب.
   - إن فشل، راجع الإعداد الإضافي أعلاه.

### الاستخدام بعد المرة الأولى

1. افتح LifeUp وLifeUp Cloud على هاتفك.
2. اضغط **Start Service** في LifeUp Cloud.
3. شغّل عميل سطح المكتب.

<br/>

## الأسئلة الشائعة

<details>
<summary>هل يمكنني إضافة مهام من سطح المكتب؟</summary>

نعم. build سطح المكتب الحالي يدعم إنشاء مهام أساسي.

لكن ليست كل خيارات المهام المتقدمة في App متاحة على سطح المكتب بعد. للإعدادات المعقدة، استخدم App على الهاتف أو استدعِ واجهات API عبر LifeUp Cloud.

</details>

<details>
<summary>ضغطت "Request LifeUp Permission" في LifeUp Cloud، لكن لم يحدث شيء / API not found.</summary>

1. إن لم يحدث شيء، ربما منحت الإذن مسبقًا.
2. إن ظهر API not found، انضم إلى beta الأعضاء وحدّث LifeUp إلى أحدث beta.

</details>

<details>
<summary>بعد قفل الهاتف لفترة، سطح المكتب لا يقرأ البيانات.</summary>

نفّذ إعداد التوافق لكل من LifeUp وLifeUp Cloud.

</details>

<details>
<summary>عندما يكون LifeUp وLifeUp Cloud في الخلفية، بعض واجهات API تفشل.</summary>

> هذا عادةً لا يؤثر على الاستخدام الأساسي لسطح المكتب، لكن قد يؤثر على استدعاءات API مخصصة.

تأكد أن LifeUp Cloud لديه إذن النافذة العائمة/الرسم فوق التطبيقات.

إذا كنت على MIUI (Xiaomi/Redmi)، فعّل أيضًا **Display UI in background** لكلا التطبيقين.

</details>

<details>
<summary>فشل التثبيت على Windows مع `Failed to launch JVM`.</summary>

مرجع: [Issue #2](https://github.com/Ayagikei/LifeUp-Desktop/issues/2)

هذا عادةً مرتبط بإعداد accessibility المحلي لـ JVM.

حل شائع: علّق هذه الأسطر في `~/.accessibility.properties`:

```txt
# assistive_technologies=com.sun.java.accessibility.AccessBridge
# screen_magnifier_present=true
```

بعد التعديل، أعد تشغيل App واختبر مجددًا.

> `~` يعني مجلد home للمستخدم.

</details>

<br/>

## المساهمة

يمكن الاطّلاع على الشفرة المصدرية لتطبيق LifeUp Desktop بموجب ترخيص [MITNC-1.0](https://github.com/Ayagikei/LifeUp-Desktop/blob/master/LICENSE)، وهو يختلف عن ترخيص MIT القياسي. راجع شروطه قبل تعديل الشفرة أو إعادة توزيعها. تسري شروط منفصلة على الخطوط والأيقونات والموارد الأخرى.

الكود المصدري:

- [Ayagikei/LifeUp-SDK](https://github.com/Ayagikei/LifeUp-SDK)
- [Ayagikei/LifeUp-Desktop](https://github.com/Ayagikei/LifeUp-Desktop)
