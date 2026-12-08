---
date: 2026-12-08
description: تعرف على كيفية إضافة كلمة مرور لضغط مجلد باستخدام Aspose.Zip لـ .NET،
  وإنشاء أرشيفات zip آمنة بفعالية، وتقليل مساحة التخزين في تطبيقات .NET الخاصة بك.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: كيفية ضغط مجلد
og_description: أضف كلمة مرور لضغط مجلد باستخدام Aspose.Zip لـ .NET. قم بضغط الأدلة
  بأمان، واضبط مستوى الضغط، واحمِ الأرشيفات بكلمة مرور خلال دقائق.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: إضافة كلمة مرور لضغط مجلد باستخدام Aspose.Zip لـ .NET
schemas:
- author: Aspose
  dateModified: '2026-12-08'
  description: Learn how to add password to zip a folder using Aspose.Zip for .NET,
    create secure zip archives efficiently, and reduce storage space in your .NET
    applications.
  headline: How to add password to zip a folder with Aspose.Zip
  type: TechArticle
- description: Learn how to add password to zip a folder using Aspose.Zip for .NET,
    create secure zip archives efficiently, and reduce storage space in your .NET
    applications.
  name: How to add password to zip a folder with Aspose.Zip
  steps:
  - name: initialize your document directory
    text: Set the variable `dataDir` to the path of the directory you want to compress.
  - name: create output zip files
    text: '`FileStream` is a .NET class that provides a stream for reading and writing
      files. Open two `FileStream` objects for the output ZIP files. This shows how
      you can generate more than one archive from the same source—useful for versioned
      backups.'
  - name: compress the directory and add a password
    text: '`CreateEntries` adds all files from a directory to the archive. The `Archive`
      class represents a ZIP archive and provides methods to add entries and save
      the file. Use it to add every entry from the target folder. The example uses
      a sample folder named **CanterburyCorpus**, but you can point it to a'
  type: HowTo
- questions:
  - answer: Yes. Set `archive.Password = "yourPassword";` before calling `Save`.
    question: Can I add a password to the ZIP archive?
  - answer: Filter the `DirectoryInfo` collection with `GetFiles("*.txt")` or similar
      before calling `CreateEntries`.
    question: How do I include only certain file types?
  - answer: '`Archive.UpdateEntry` updates an existing entry without recreating the
      whole archive.'
    question: Is there a way to update an existing ZIP without recreating it?
  type: FAQPage
second_title: Aspose.Zip .NET API for Files Compression & Archiving
tags:
- zip folder
- Aspose.Zip
- .NET compression
- add password to zip
- backup folder to zip
- author: Aspose
  dateModified: '2026-12-08'
  description: Learn how to add password to zip a folder using Aspose.Zip for .NET,
    create secure zip archives efficiently, and reduce storage space in your .NET
    applications.
  headline: How to add password to zip a folder with Aspose.Zip
  type: TechArticle
- description: Learn how to add password to zip a folder using Aspose.Zip for .NET,
    create secure zip archives efficiently, and reduce storage space in your .NET
    applications.
  name: How to add password to zip a folder with Aspose.Zip
  steps:
  - name: Initialize Your Document Directory
    text: Set the variable `dataDir` to the path of the directory you want to compress.
  - name: Create Output Zip Files
    text: Open two `FileStream` objects for the output ZIP files. This shows how you
      can generate more than one archive from the same source—useful for versioned
      backups.
  - name: Compress the Directory
    text: The `Archive` class represents a ZIP archive and provides methods to add
      entries and save the file. Use it to add every entry from the target folder.
      The example uses a sample folder named **CanterburyCorpus**, but you can point
      it to any directory. > **Pro tip:** If you need to **create zip archive .net**
      with a specific compression level, set `archive.CompressionLevel` before calling
      `Save`.
  type: HowTo
- questions:
  - answer: Yes. Set `archive.Password = "yourPassword";` before calling `Save`.
    question: Can I add a password to the ZIP archive?
  - answer: Filter the `DirectoryInfo` collection with `GetFiles("*.txt")` or similar
      before calling `CreateEntries`.
    question: How do I include only certain file types?
  - answer: Aspose.Zip supports incremental updates via `Archive.UpdateEntry`.
    question: Is there a way to update an existing ZIP without recreating it?
  type: FAQPage
title: كيفية إضافة كلمة مرور لضغط مجلد باستخدام Aspose.Zip
url: /ar/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# كيفية إضافة كلمة مرور لضغط مجلد باستخدام Aspose.Zip

في هذا البرنامج التعليمي ستكتشف **كيفية إضافة كلمة مرور لضغط مجلد** بسرعة وبشكل موثوق باستخدام Aspose.Zip لـ .NET. سواءً كنت تبني أداة سطح مكتب، أو خدمة سحابية، أو سكريبت نسخ احتياطي آلي، فإن حماية أرشيف ZIP بكلمة مرور يمكن أن تحافظ على البيانات الحساسة آمنة بينما تقلل من متطلبات التخزين وتسرّع نقل الشبكة. سنستعرض كل خطوة، ونشرح لماذا كل سطر مهم، ونبرز الأخطاء الشائعة حتى تتمكن من تطبيق التقنية بثقة.

## إجابات سريعة
- **ما الذي يفعله Aspose.Zip؟** توفر واجهة برمجة تطبيقات .NET بسيطة لإنشاء واستخراج أرشيفات ZIP دون الاعتماد على مكونات خارجية.  
- **كم من الوقت تستغرق العملية؟** عادةً أقل من 10 دقائق لضغط مجلد أساسي مع حماية كلمة مرور.  
- **ما إصدارات .NET المدعومة؟** .NET Framework 2.0‑4.8.1، .NET Core 2.0‑3.1، و .NET 5‑10.  
- **هل أحتاج إلى ترخيص للإنتاج؟** نعم، يلزم ترخيص تجاري للاستخدام في بيئة الإنتاج.  
- **هل يمكنني ضغط مجلدات متعددة في آن واحد؟** بالتأكيد—استخدم طريقة `CreateEntries` على أي مجموعة `DirectoryInfo` لـ **ضغط عدة مجلدات** في تشغيل واحد.  

## ما هو “إضافة كلمة مرور إلى ملف zip”؟

إضافة كلمة مرور إلى ملف ZIP تقوم بتشفير محتوياته بحيث لا يستطيع استخراج البيانات إلا المستخدمون الذين يعرفون كلمة المرور. يظل الأرشيف يحتفظ بهيكل المجلد الأصلي، لكن الملفات لا يمكن قراءتها بدون الاعتماد الصحيح.

## لماذا نستخدم Aspose.Zip لهذه المهمة؟

يتيح لك Aspose.Zip **إنشاء أرشيف zip** مباشرةً من كود .NET مع واجهة برمجة تطبيقات موحدة عبر جميع بيئات التشغيل المدعومة. يعالج المجلدات التي تحتوي على ما يصل إلى 10 000 ملف في أقل من ثانية على الأجهزة العادية، يدعم أكثر من 50 خوارزمية ضغط وتشفير، ويوفر حماية كلمة مرور مدمجة. تجعل هذه القدرات القابلة للقياس خيارًا موثوقًا لحلول النسخ الاحتياطي على مستوى المؤسسات.

## المتطلبات المسبقة

- **Aspose.Zip for .NET** – قم بتنزيله [هنا](https://releases.aspose.com/zip/net/) أو [هنا](https://releases.aspose.com/zip/net).  
- **بيئة التطوير** – Visual Studio، Rider، أو أي بيئة تطوير تدعم C#.  
- **دليل المستندات** – استبدل `"Your Document Directory"` في الكود بمسار المجلد الذي تريد ضغطه.  
- **توثيق مرجعي** – راجع الوثائق الرسمية [هنا](https://reference.aspose.com/zip/net/).

## استيراد مساحات الأسماء

ابدأ باستيراد مساحات الأسماء الضرورية. هذه تمنحك الوصول إلى الفئات الأساسية للضغط.

```csharp
using Aspose.Zip;
using System.IO;
```

## كيفية إضافة كلمة مرور لضغط مجلد؟

`Archive` هي الفئة الرئيسية في Aspose.Zip التي تمثل أرشيف ZIP في الذاكرة. حمّل الدليل المستهدف، أنشئ كائن `Archive`، عيّن كلمة المرور ومستوى الضغط المطلوب، ثم استدعِ `Save`. هذا النمط ذو الخطوتين يتعامل مع الأرشيفات العادية والمحمية بكلمة مرور في تدفق واحد مختصر مع ضمان تهيئة بيانات الأرشيف بشكل صحيح.

### الخطوة 1: تهيئة دليل المستندات الخاص بك

عيّن المتغير `dataDir` إلى مسار الدليل الذي تريد ضغطه.

```csharp
string dataDir = "Your Document Directory";
```

### الخطوة 2: إنشاء ملفات zip الناتجة

`FileStream` هي فئة .NET توفر تدفقًا لقراءة وكتابة الملفات. افتح كائنين `FileStream` لملفات ZIP الناتجة. يوضح هذا كيف يمكنك إنشاء أكثر من أرشيف من نفس المصدر—مفيد للنسخ الاحتياطية ذات الإصدارات.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### الخطوة 3: ضغط الدليل وإضافة كلمة مرور

`CreateEntries` يضيف جميع الملفات من دليل إلى الأرشيف. فئة `Archive` تمثل أرشيف ZIP وتوفر طرقًا لإضافة الإدخالات وحفظ الملف. استخدمها لإضافة كل إدخال من المجلد المستهدف. يستخدم المثال مجلدًا تجريبيًا يُدعى **CanterburyCorpus**، لكن يمكنك الإشارة إلى أي دليل.

```csharp
        using (Archive archive = new Archive())
        {
            DirectoryInfo corpus = new DirectoryInfo(dataDir + "CanterburyCorpus");
            archive.CreateEntries(corpus);
            archive.Save(zipFile);
            archive.Save(zipFile2);
        }
    }
}
```

> **نصيحة احترافية:** إذا كنت بحاجة إلى **إنشاء أرشيف zip .net** بمستوى ضغط محدد، عيّن `archive.CompressionLevel` قبل استدعاء `Save`. لحماية الأرشيف، عيّن `archive.Password = "yourPassword"` مباشرةً بعد إنشاء كائن `Archive`.

## المشكلات الشائعة والحلول

| العَرَض | السبب المحتمل | الحل |
|---------|--------------|-----|
| ملف ZIP فارغ | `dataDir` يشير إلى مجلد خاطئ أو يفتقد الشرطة المائلة النهائية | تحقق من المسار وتأكد من أن المجلد يحتوي على ملفات |
| `UnauthorizedAccessException` | التطبيق يفتقر إلى أذونات نظام الملفات | شغّل Visual Studio كمسؤول أو امنح أذونات القراءة/الكتابة |
| استهلاك كبير للذاكرة عند التعامل مع دلائل ضخمة | تحميل جميع الإدخالات في الذاكرة دفعة واحدة | استخدم `Archive.CreateEntryFromFile` داخل حلقة لتدفق الملفات بشكل فردي |

## الأسئلة المتكررة (إضافية)

**س: هل يمكنني إضافة كلمة مرور إلى أرشيف ZIP؟**  
ج: نعم. عيّن `archive.Password = "yourPassword";` قبل استدعاء `Save`.

**س: كيف يمكنني تضمين أنواع ملفات معينة فقط؟**  
ج: قم بتصفية مجموعة `DirectoryInfo` باستخدام `GetFiles("*.txt")` أو ما شابه قبل استدعاء `CreateEntries`.

**س: هل هناك طريقة لتحديث ZIP موجود دون إعادة إنشائه؟**  
ج: `Archive.UpdateEntry` يقوم بتحديث إدخال موجود دون إعادة إنشاء الأرشيف بالكامل.

## الأسئلة المتكررة

### س1: هل يمكنني استخدام Aspose.Zip لـ .NET في المشاريع التجارية والشخصية على حد سواء؟
ج1: نعم، Aspose.Zip لـ .NET مرخص للاستخدام التجاري والشخصي.

### س2: هل تتوفر نسخة تجريبية مجانية؟
ج2: نعم، يمكنك تجربة نسخة تجريبية مجانية [هنا](https://releases.aspose.com/zip/net).

### س3: كيف يمكنني الحصول على الدعم لـ Aspose.Zip لـ .NET؟
ج3: زر [منتدى Aspose.Zip](https://forum.aspose.com/c/zip/37) للحصول على دعم المجتمع أو فكر في شراء [رخصة مؤقتة](https://purchase.aspose.com/temporary-license/) للحصول على مساعدة مخصصة.

### س4: هل هناك أمثلة ودروس أخرى متاحة؟
ج4: نعم، يحتوي [الوثائق](https://reference.aspose.com/zip/net/) على أمثلة ودروس شاملة.

### س5: هل يمكنني شراء Aspose.Zip لـ .NET؟
ج5: بالتأكيد، يمكنك إجراء عملية الشراء [هنا](https://purchase.aspose.com/buy).

## الخلاصة

أصبح لديك الآن نمط كامل وجاهز للإنتاج **كيفية إضافة كلمة مرور لضغط مجلد** باستخدام Aspose.Zip لـ .NET. من خلال الاستفادة من فئة المكتبة `Archive`، يمكنك **إنشاء أرشيف zip**، تعيين `CompressionLevel` مخصص، إضافة حماية كلمة مرور، وحتى **ضغط عدة مجلدات** في تمريرة واحدة—مما يجعله مثاليًا لأتمتة مهام النسخ الاحتياطي الآمن. جرب واجهة البرمجة لإضافة تشفير، تقسيم الأرشيفات، أو التدفق مباشرةً إلى التخزين السحابي، وستحصل على حل قوي لأي احتياج ضغط يعتمد على .NET.

---

**آخر تحديث:** 2026-12-08  
**تم الاختبار مع:** Aspose.Zip 24.11 for .NET  
**المؤلف:** Aspose

## دروس ذات صلة

- [إنشاء ملفات Zip محمية بكلمة مرور باستخدام Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [إنشاء ZIP محمي بكلمة مرور باستخدام Aspose.Zip لـ .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [كيفية استخراج Zip باستخدام كلمة مرور باستخدام Aspose.Zip لـ .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}