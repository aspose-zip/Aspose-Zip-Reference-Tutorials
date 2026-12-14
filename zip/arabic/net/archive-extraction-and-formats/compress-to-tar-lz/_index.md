---
date: 2026-12-14
description: تعلم كيفية إضافة ملفات إلى أرشيف tar وإنشاء ملف tar.lz باستخدام Aspose.Zip
  for .NET API، مع تغطية سيناريوهات الملف الواحد والملف المتعدد بأمثلة واضحة.
keywords:
- add files to tar archive
- how to compress tar.lz
- create tar.lz archive
- compress files to tar.lz
- how to create tar.lz
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to add files to a tar archive and create tar.lz archives
    efficiently using Aspose.Zip for .NET.
  headline: Add files to tar archive with Aspose.Zip for .NET
  type: TechArticle
- description: Step‑by‑step guide to compress multiple files into a tar.lz archive
    using Aspose.Zip for .NET.
  name: Add files to tar archive with Aspose.Zip for .NET
  steps:
  - name: Compress a single file
    text: The first example shows the most basic scenario – adding one file to a TAR
      archive and then saving it as a **tar.lz** file. The `TarArchive` class represents
      a TAR container that can hold multiple files. **Explanation** - `new TarArchive()`
      creates an empty TAR container. - `Crea
  - name: Compress multiple files in one archive
    text: Often you’ll need to bundle several files together. Just call `CreateEntry`
      for each file before saving. This demonstrates **add files to tar lz** and effectively
      **compress multiple files tar**. **Explanation** - The code follows the same
      pattern as Step 1, but adds a second entry (`lcet10.txt`). -
  - name: Specify your document directory
    text: Replace the placeholder with the actual path where your source files live.
      This path is used by the examples above. **Explanation** - Set `dataDir` to
      a fully‑qualified folder path, e.g., `@"C:\MyFiles\"`. - Keeping the directory
      in a variable makes the code reusable and easier to maintain.
  type: HowTo
- questions:
  - answer: Aspose.Zip for .NET.
    question: What library should I use?
  - answer: About 5‑10 minutes for a basic example.
    question: How long does the implementation take?
  - answer: A free trial works for testing; a commercial license is required for production.
    question: Do I need a license?
  - answer: .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.
    question: Which .NET versions are supported?
  - answer: Yes – just add more entries before saving.
    question: Can I compress multiple files at once?
  type: FAQPage
lastmod: 2026-12-14
linktitle: ضغط إلى TarLz
og_description: تعلم كيفية إضافة ملفات إلى أرشيف tar وتوليد أرشيف tar.lz باستخدام
  Aspose.Zip for .NET. الدليل يوضح أمثلة الملف الواحد والملف المتعدد، المتطلبات، ونصائح
  استكشاف الأخطاء.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: إضافة ملفات إلى أرشيف tar باستخدام Aspose.Zip for .NET
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: Learn how to add files to a tar archive and create a tar.lz file using
    the Aspose.Zip for .NET API, covering single‑file and multi‑file scenarios with
    clear examples.
  headline: Add files to tar archive with Aspose.Zip for .NET
  type: TechArticle
- description: Learn how to add files to a tar archive and create a tar.lz file using
    the Aspose.Zip for .NET API, covering single‑file and multi‑file scenarios with
    clear examples.
  name: Add files to tar archive with Aspose.Zip for .NET
  steps:
  - name: compress a single file
    text: The `TarArchive` class is Aspose.Zip's top‑level object that represents
      a single TAR file in memory. **Explanation** - `new TarArchive()` creates an
      empty TAR container. - `CreateEntry` adds the file `alice29.txt` from your `dataDir`.
      - `SaveLzipped` writes the archive to disk and applies LZ compres
  - name: compress multiple files in one archive
    text: '`CreateEntry` adds a new file entry to the archive. You can call it repeatedly
      to bundle as many files as needed. **Explanation** - The code follows the same
      pattern as Step 1, but adds a second entry (`lcet10.txt`). - You can repeat
      `CreateEntry` as many times as required; the library automatically'
  - name: specify your document directory
    text: Set `dataDir` to a fully‑qualified folder path, e.g., `@"C:\MyFiles\"`.
      Keeping the directory in a variable makes the code reusable and easier to maintain.
  type: HowTo
- questions:
  - answer: Aspose.Zip for .NET.
    question: What library should I use?
  - answer: About 5‑10 minutes for a basic example.
    question: How long does the implementation take?
  - answer: A free trial works for testing; a commercial license is required for production.
    question: Do I need a license?
  - answer: .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.
    question: Which .NET versions are supported?
  - answer: Yes – just add more entries before saving.
    question: Can I compress multiple files at once?
  type: FAQPage
second_title: Aspose.Zip .NET API for Files Compression & Archiving
tags:
- add files to tar archive
- Aspose.Zip
- C# tar compression
- .NET archiving
title: إضافة ملفات إلى أرشيف tar باستخدام Aspose.Zip for .NET
url: /ar/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# إضافة ملفات إلى أرشيف tar باستخدام Aspose.Zip لـ .NET

في تطوير .NET الحديث، غالبًا ما تحتاج إلى **إضافة ملفات إلى أرشيف tar** وضغطه لتقليل حجم النشر وأوقات نقل الشبكة. سواء كنت تُعد نسخة احتياطية، أو تجمع موارد للتحميل إلى السحابة، أو تنشئ حزمة توزيع، فإن أرشيف tar.lz يمنحك أفضل ما في العالمين: تجميع ملفات بسيط بالإضافة إلى ضغط LZ عالي النسبة. يوضح هذا الدليل خطوة بخطوة تنفيذًا نظيفًا وجاهزًا للإنتاج باستخدام Aspose.Zip لـ .NET.

## إجابات سريعة
- **ما المكتبة التي يجب أن أستخدمها؟** Aspose.Zip for .NET.  
- **كم من الوقت تستغرق العملية؟** حوالي 5‑10 دقائق لمثال أساسي.  
- **هل أحتاج إلى ترخيص؟** النسخة التجريبية المجانية تعمل للاختبار؛ يتطلب الترخيص التجاري للإنتاج.  
- **ما إصدارات .NET المدعومة؟** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **هل يمكنني ضغط ملفات متعددة مرة واحدة؟** نعم – فقط أضف المزيد من الإدخالات قبل الحفظ.

## كيفية إضافة ملفات إلى أرشيف tar باستخدام Aspose.Zip لـ .NET؟

حمّل ملفات المصدر الخاصة بك، أنشئ كائن `TarArchive`، أضف كل ملف باستخدام `CreateEntry`، واختتم باستدعاء `SaveLzipped`. تمثل فئة `TarArchive` حاوية TAR يمكنها احتواء ملفات متعددة. طريقة `CreateEntry` تضيف إدخال ملف إلى الأرشيف. تقوم المكتبة ببناء بنية TAR وتطبيق ضغط LZMA داخليًا، لتنتج ملفًا واحدًا `*.tar.lz` في بضع أسطر من الشيفرة فقط. يعمل ذلك بشكل ثابت على Windows وLinux وmacOS دون أي تبعيات أصلية.

## ما هو ضغط tar.lz؟

`tar.lz` هو أرشيف TAR تم ضغطه باستخدام خوارزمية LZMA (غالبًا ما يُشار إليها ببساطة بـ **LZ**). يجمع بين بساطة تجميع ملفات TAR ونسبة ضغط عالية بفضل LZ، مما يجعله مثاليًا لملفات النسخ الاحتياطي، توزيع الحزم، أو أي سيناريو حيث تكون عرض النطاق مهمًا.

## لماذا نستخدم Aspose.Zip لـ .NET؟

Aspose.Zip توفر حلاً مُدارًا بالكامل، متعدد المنصات لإنشاء أرشيفات TAR وZIP وذات ضغط LZ دون أدوات خارجية، يدعم **35+ تنسيقات أرشيف**، ويقدم حتى **30 % تحسين في الضغط** على الملفات الكبيرة. كما توفر المكتبة استثناءات مفصلة لمعالجة الأخطاء بشكل قوي، وتتكامل بسلاسة مع أطر تسجيل .NET، وتوفر أحداث تقدم للعمليات الطويلة.

## المتطلبات المسبقة
- **مكتبة Aspose.Zip لـ .NET** – قم بتنزيلها من [صفحة تنزيل Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- مجلد يحتوي على الملفات التي تريد أرشفتها. سيتم تخزين مسار هذا المجلد في المتغير `dataDir` (ستقوم بتعيينه في الخطوة 3).

## استيراد مساحات الأسماء
أضف مساحات الأسماء المطلوبة حتى يعرف المترجم أين يجد الفئات التي سنستخدمها.

```csharp
using System;
using Aspose.Zip.Tar;
```

## كيفية إنشاء أرشيف tar.lz – دليل خطوة بخطوة

### الخطوة 1: ضغط ملف واحد
فئة `TarArchive` هي الكائن الأعلى مستوى في Aspose.Zip الذي يمثل ملف TAR واحد في الذاكرة.  

**شرح**

- `new TarArchive()` ينشئ حاوية TAR فارغة.  
- `CreateEntry` يضيف الملف `alice29.txt` من `dataDir` الخاص بك.  
- `SaveLzipped` يكتب الأرشيف إلى القرص ويطبق ضغط LZ، منتجًا `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### الخطوة 2: ضغط ملفات متعددة في أرشيف واحد
`CreateEntry` يضيف إدخال ملف جديد إلى الأرشيف. يمكنك استدعاؤه بشكل متكرر لتجميع عدد أي من الملفات حسب الحاجة.  

**شرح**

- يتبع الكود نفس النمط كما في الخطوة 1، لكنه يضيف إدخالًا ثانيًا (`lcet10.txt`).  
- يمكنك تكرار `CreateEntry` عدد المرات المطلوبة؛ المكتبة تحافظ تلقائيًا على بنية TAR الداخلية.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### الخطوة 3: تحديد دليل المستند الخاص بك
عيّن `dataDir` إلى مسار مجلد كامل، مثل `@"C:\MyFiles\"`. حفظ الدليل في متغير يجعل الشيفرة قابلة لإعادة الاستخدام وأسهل في الصيانة.

```csharp
string dataDir = "Your Document Directory";
```

## كيفية ضغط ملفات tar.lz باستخدام Aspose.Zip لـ .NET؟

أنشئ كائن `TarArchive`، أضف كل ملف مصدر باستخدام `CreateEntry`، ثم استدعِ `SaveLzipped`. تتعامل API مع تخزين مؤقت للتيار وضغط LZMA، لذا تحصل على ملف `*.tar.lz` مضغوط دون كتابة ملفات وسيطة إلى القرص.

## كيفية إنشاء أرشيف tar.lz باستخدام Aspose.Zip لـ .NET؟

أنشئ كائن `TarArchive`، زوده بالملفات المطلوبة عبر `CreateEntry`، وأخيرًا استدعِ `SaveLzipped`. تقوم الطريقة بكتابة الأرشيف المضغوط مباشرة إلى الموقع المستهدف، وتدعم أرشيفات تصل إلى **2 GB** دون تحميل المحتوى بالكامل إلى الذاكرة.

## المشكلات الشائعة & استكشاف الأخطاء

| العَرَض | السبب المحتمل | الحل |
|---------|--------------|-----|
| `FileNotFoundException` عند تشغيل العينة | `dataDir` يشير إلى مجلد غير موجود أو اسم الملف مكتوب بشكل خاطئ | تحقق من المسار وأسماء الملفات؛ استخدم `Path.Combine` للسلامة. |
| ملف الإخراج هو **0 KB** | `archive.SaveLzipped` تم استدعاؤه قبل إضافة أي إدخالات | تأكد من وجود استدعاء واحد على الأقل لـ `CreateEntry` قبل `SaveLzipped`. |
| يبدو أن الضغط بطيء | ملفات كبيرة بحجم المخزن المؤقت الافتراضي | فكّر في معالجة الملفات على دفعات أو استخدام I/O غير متزامن إذا كانت الأداء أمرًا حاسمًا. |

## الأسئلة المتكررة

**س:** هل يمكنني ضغط ملفات بأي حجم باستخدام Aspose.Zip لـ .NET؟  
**ج:** نعم، المكتبة تتعامل مع الملفات الصغيرة والكبيرة جدًا؛ يمكنها معالجة أرشيفات تصل إلى **2 GB** دون تحميل الأرشيف بالكامل إلى الذاكرة.

**س:** هل الكود متوافق مع أحدث إصدار من Aspose.Zip؟  
**ج:** العينة تستهدف الإصدار الحالي؛ احرص دائمًا على تحديث حزمة NuGet للحصول على إصلاحات الأخطاء والميزات الجديدة.

**س:** هل هناك اعتبارات ترخيص؟  
**ج:** يتطلب الترخيص التجاري للاستخدام في الإنتاج. راجع تفاصيل الترخيص على [موقع Aspose](https://purchase.aspose.com/buy).

**س:** هل يمكنني استخدام هذا في مشروع تجاري؟  
**ج:** بالطبع – بمجرد حصولك على ترخيص صالح، يمكنك تضمين المكتبة في أي تطبيق تجاري.

**س:** أين يمكنني الحصول على مساعدة إذا واجهت مشاكل؟  
**ج:** قم بزيارة [منتدى Aspose.Zip](https://forum.aspose.com/c/zip/37) للحصول على دعم المجتمع والمساعدة الرسمية.

---

**آخر تحديث:** 2026-12-14  
**تم الاختبار مع:** Aspose.Zip لـ .NET (أحدث إصدار)  
**المؤلف:** Aspose  

---

## دروس ذات صلة

- [إنشاء أرشيف tar وإضافة ملفات إلى tar باستخدام Aspose.Zip لـ .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [كيفية ضغط tar وإنشاء TarBz2 باستخدام Aspose.Zip لـ .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [إضافة ملفات إلى tar وإنشاء أرشيف tarxz باستخدام Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}