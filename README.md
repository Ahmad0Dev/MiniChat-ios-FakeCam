<div align="center">

# iOS Video Stream Interception

### Camera-Frame Interception · Real-Time Media Substitution · iOS Reverse Engineering

**تقنية اعتراض تدفق الفيديو واستبدال إطارات الكاميرا على iOS**

**Research & Proof of Concept · بحث وتجربة لإثبات الفكرة**

**By AhmadDev**

</div>

---

> **Project identity / هوية المشروع**
>
> This is a **video-stream interception technique**, not an application built specifically for MiniChat. **MiniChat was used only as a proof-of-concept test environment.** The current prototype contains application-specific integration code and is **not a universal, ready-to-use solution for every iOS application**.
>
> المشروع يهدف إلى تطوير **تقنية لاعتراض تدفق الفيديو واستبدال إطارات الكاميرا**، وليس تطبيقًا مخصصًا لـ **MiniChat**. استخدمت MiniChat **كبيئة تجربة لإثبات الفكرة فقط**. يحتوي التنفيذ التجريبي الحالي على مكونات مرتبطة بتطبيق الاختبار، ويحتاج نقله إلى تطبيقات أخرى إلى **تكييف واختبار مستقلين**.

![iOS Video Stream Interception — Architecture](docs/architecture.svg)

---

<a id="arabic"></a>

## العربية

### 1. نبذة عن المشروع

طوّرت تقنية بحثية على **iOS** تسمح باعتراض إطارات الفيديو في مسار التقاط الكاميرا الخاص بأحد التطبيقات، ثم استبدال الإطارات المرسلة إلى مسار الفيديو بوسائط يختارها المستخدم، مثل **صورة ثابتة** أو **فيديو من المعرض**.

المشروع هو **نموذج بحثي لإثبات مفهوم Video Stream Interception / Frame Substitution**، وليس نسخة من تطبيق مكالمات أو إضافة حصرية لتطبيق بعينه.

**حدود النسخة الحالية:** استُخدم تطبيق MiniChat للتحقق من الفكرة عمليًا. بعض نقاط الاعتراض وتصفية الحزمة في الشيفرة الحالية خاصة ببيئة الاختبار، ولا يعني نجاح النموذج فيها أن المنظومة تعمل مباشرةً مع بقية التطبيقات دون تعديل.

### 2. الأهداف والقدرات

| المكوّن | الوظيفة |
|:---|:---|
| **Camera Frame Interception** | اعتراض إطارات الكاميرا في مسار الفيديو الخاص بالتطبيق المختبَر |
| **Media Source Selection** | اختيار صورة أو فيديو من وسائط الجهاز |
| **Frame Preparation** | تحضير الصور والإطارات وتحويلها إلى صيغة مناسبة لمسار الفيديو |
| **Video Playback Loop** | قراءة الفيديو إطارًا بإطار وتكرار التشغيل وفق حالة المصدر |
| **Control Panel** | واجهة لتفعيل الاعتراض وإيقافه وتحديد المصدر ومعاينته |
| **Output Handling** | إرسال الإطارات البديلة إلى مستهلك الفيديو في البيئة التجريبية |
| **Fallback Behavior** | إدارة حالة عدم توفر إطار بديل بدل تمرير مصدر غير مقصود |
| **Research Integration** | ربط التقنية بمسار الفيديو الخاص بتطبيق الاختبار؛ والتكييف حسب التطبيق عند التوسع |

### 3. المعمارية العامة

يتكون النموذج من أربع طبقات وظيفية مترابطة:

1. **واجهة التحكم:** اختيار المصدر وتعديل الحالة والمعاينة.
2. **تجهيز الوسائط:** تحميل الصورة أو الفيديو وقراءة الإطارات وتحضير Pixel Buffers.
3. **طبقة اعتراض الفيديو:** استلام إطارات مسار الكاميرا داخل التطبيق واستبدالها وفق حالة التشغيل.
4. **مسار الإخراج:** إيصال الإطارات الناتجة إلى واجهة الفيديو أو المستهلك الداخلي في تطبيق الاختبار.

المخطط في أعلى الصفحة يشرح تدفق البيانات **بصورة عامة** دون تصوير MiniChat باعتباره جزءًا من هوية المشروع.

### 4. التقنيات والمكونات البرمجية

- **Objective-C وSwift:** تنفيذ طبقة الاعتراض وواجهة التحكم وأجزاء إدارة الوسائط.
- **AVFoundation:** قراءة محتوى الفيديو وتجهيز الإطارات.
- **CoreVideo / CoreMedia:** التعامل مع Pixel Buffers وعينات الفيديو.
- **WebRTC capture pipeline:** أحد مسارات التقاط الفيديو التي دُرست في نموذج الاختبار.
- **Theos / Dynamic Library:** بناء النموذج التجريبي وفق البيئة اللازمة لاختباره.

تحتفظ ملفات المصدر التجريبية بأسماء تاريخية مثل `FakeCam.m` و`FakeCam.swift` و`FakeCam.plist`. هذه **أسماء مكونات داخلية** ولا تعني أن نطاق البحث مقتصر على التطبيق الذي استُخدم للتجربة.

### 5. ما الذي أثبتته التجربة، وما الذي لم تثبته؟

**أثبت نموذج البحث إمكانية تصميم وتنفيذ مسار برمجي لاعتراض إطارات الكاميرا واستبدالها داخل تطبيق الاختبار**، مع واجهة للتحكم بالمصدر وآلية لتحضير الإطارات.

**لا أدّعي** أن الشيفرة الحالية تعترض فيديو كل تطبيقات iOS تلقائيًا، أو أنها تعدّل كاميرا النظام بأكملها، أو أنها تعمل دون تكييف مع جميع إصدارات التطبيقات. تتغير نقاط التكامل بحسب بنية التطبيق ومسار الوسائط وإصدار نظام التشغيل.

### 6. استخدام مسؤول وحقوق المشروع

هذا المشروع مخصص **للبحث والتطوير والاختبارات المصرّح بها**. ينبغي استخدام التقنية فقط على البرامج والبيئات التي تتوفر صلاحية قانونية لتعديلها واختبارها، مع احترام الخصوصية وعدم استخدام الفيديو البديل لتضليل المشاركين.

**© AhmadDev 2026 — جميع الحقوق محفوظة.**

---

<a id="english"></a>

## English

### 1. Overview

I developed an **iOS video stream interception** research prototype that intercepts camera frames within an application's video-capture pipeline and substitutes frames derived from **a selected image or video**.

The project explores **camera-frame interception and real-time media substitution**. It is **not a MiniChat-specific product or a replacement video-calling application**.

**Prototype scope:** MiniChat served only as the **initial proof-of-concept test application**. The current code contains app-specific capture integration and bundle filtering, so additional applications require their own integration work and compatibility validation.

### 2. Research Capabilities

| Component | Role |
|:---|:---|
| **Camera Frame Interception** | Observe and replace camera frames within the tested application pipeline |
| **Media Source Selection** | Choose an image or video as an alternate source |
| **Frame Preparation** | Convert source media into a form accepted by the capture pipeline |
| **Video Playback Loop** | Read video frames sequentially and support looping |
| **Control Panel** | Enable/disable the prototype, select media, and review state |
| **Output Handling** | Pass substituted frames to the application-level video consumer |
| **Fallback Behavior** | Handle missing replacement frames without unintended source exposure |
| **Research Integration** | Adapt the technique to a particular app's capture architecture |

### 3. High-Level Architecture

1. **Control layer:** media selection, current state, and preview.
2. **Media layer:** image/video loading, decoding, conversion, and frame timing.
3. **Interception layer:** application-level camera-frame handling and substitution.
4. **Output layer:** delivery of prepared frames to the application's video pipeline.

The diagram above presents this as a **general technique**, rather than an architecture belonging to the MiniChat application.

### 4. Implementation Technologies

- **Objective-C and Swift** for the interception prototype, controls, and supporting components.
- **AVFoundation** for media reading and video-frame handling.
- **CoreVideo / CoreMedia** for pixel buffers and video samples.
- **WebRTC-related capture handling** in the original test integration.
- **Theos and dynamic-library tooling** used in building the research prototype.

Source filenames such as `FakeCam.m`, `FakeCam.swift`, and `FakeCam.plist` are retained for source-code continuity. They do not define the research project's scope.

### 5. Demonstrated Scope and Limitations

The proof of concept demonstrates an implementation of **camera-frame interception and media substitution in a controlled iOS application test case**, supported by media-source controls and frame processing.

The current code is **not a system-wide virtual camera driver** and is **not guaranteed to run unmodified in arbitrary iOS applications**. Porting to other applications depends on their video pipelines, OS versions, and integration requirements.

### 6. Responsible Research and Ownership

This project is intended for **authorized research and development**. Use it only in environments and applications you are entitled to test or modify; respect privacy and avoid misleading participants about the origin of video streams.

**© AhmadDev 2026. All rights reserved.**

---

<div align="center">

**iOS Video Stream Interception** · Research Prototype · By AhmadDev

</div>
