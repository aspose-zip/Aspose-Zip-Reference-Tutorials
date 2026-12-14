---
date: 2026-12-14
description: เรียนรู้วิธีเพิ่มไฟล์ลงใน tar archive และสร้างไฟล์ tar.lz ด้วย Aspose.Zip
  for .NET API โดยครอบคลุมสถานการณ์ single‑file และ multi‑file พร้อมตัวอย่างที่ชัดเจน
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
linktitle: การบีบอัดเป็น TarLz
og_description: เรียนรู้วิธีเพิ่มไฟล์ลงใน tar archive และสร้าง tar.lz archive ด้วย
  Aspose.Zip for .NET คู่มือแสดงตัวอย่าง single‑file และ multi‑file, ข้อกำหนดเบื้องต้น,
  และเคล็ดลับการแก้ไขปัญหา
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: เพิ่มไฟล์ลงใน tar archive ด้วย Aspose.Zip สำหรับ .NET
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
title: เพิ่มไฟล์ลงใน tar archive ด้วย Aspose.Zip สำหรับ .NET
url: /th/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# เพิ่มไฟล์ลงใน tar archive ด้วย Aspose.Zip สำหรับ .NET

ในงานพัฒนา .NET สมัยใหม่ คุณมักต้อง **เพิ่มไฟล์ลงใน tar archive** และบีบอัดเพื่อลดขนาดการปรับใช้และเวลาการถ่ายโอนข้อมูลผ่านเครือข่าย ไม่ว่าคุณจะกำลังเตรียมสำรองข้อมูล, รวมทรัพยากรเพื่ออัปโหลดคลาวด์, หรือสร้างแพคเกจแจกจ่าย, tar.lz archive จะให้คุณได้ทั้งความง่ายในการจัดกลุ่มไฟล์และอัตราการบีบอัด LZ ที่สูง คู่มือฉบับนี้จะพาคุณผ่านการทำงานที่สะอาดและพร้อมใช้งานในระดับผลิตโดยใช้ Aspose.Zip สำหรับ .NET

## คำตอบอย่างรวดเร็ว
- **คุณควรใช้ไลบรารีอะไร?** Aspose.Zip สำหรับ .NET.  
- **การดำเนินการใช้เวลานานเท่าไหร่?** ประมาณ 5‑10 นาทีสำหรับตัวอย่างพื้นฐาน.  
- **ฉันต้องมีลิขสิทธิ์หรือไม่?** ทดลองใช้ฟรีได้สำหรับการทดสอบ; ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์.  
- **เวอร์ชัน .NET ใดที่รองรับ?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **ฉันสามารถบีบอัดหลายไฟล์พร้อมกันได้หรือไม่?** ได้ – เพียงเพิ่มรายการเพิ่มเติมก่อนบันทึก.

## วิธีเพิ่มไฟล์ลงใน tar archive ด้วย Aspose.Zip สำหรับ .NET?

โหลดไฟล์ต้นทางของคุณ, สร้างอินสแตนซ์ `TarArchive`, เพิ่มไฟล์แต่ละไฟล์ด้วย `CreateEntry`, แล้วจบด้วยการเรียก `SaveLzipped`. คลาส `TarArchive` แสดงถึงคอนเทนเนอร์ TAR ที่สามารถเก็บไฟล์หลายไฟล์ได้. เมธอด `CreateEntry` จะเพิ่มรายการไฟล์เข้าไปใน archive. ไลบรารีจะสร้างโครงสร้าง TAR และใช้การบีบอัด LZMA ภายใน, ส่งออกไฟล์ `*.tar.lz` เพียงไม่กี่บรรทัดของโค้ด. ทำงานสม่ำเสมอบน Windows, Linux, และ macOS โดยไม่ต้องพึ่งพาไลบรารีเนทีฟใด ๆ.

## tar.lz compression คืออะไร?

`tar.lz` คือ TAR archive ที่ถูกบีบอัดด้วยอัลกอริทึม LZMA (ซึ่งมักเรียกสั้น ๆ ว่า **LZ**). มันผสานความเรียบง่ายของการจัดกลุ่มไฟล์ของ TAR กับอัตราการบีบอัดสูงของ LZ ทำให้เหมาะสำหรับไฟล์สำรอง, การแจกจ่ายแพคเกจ, หรือสถานการณ์ใด ๆ ที่แบนด์วิธเป็นปัจจัยสำคัญ.

## ทำไมต้องใช้ Aspose.Zip สำหรับ .NET?

Aspose.Zip ให้โซลูชัน pure‑managed, ข้ามแพลตฟอร์ม ที่สร้าง TAR, ZIP, และ archive ที่ใช้ LZ ได้โดยไม่ต้องใช้เครื่องมือภายนอก, รองรับ **35+ รูปแบบ archive**, และให้การบีบอัดที่ดีกว่า **30 %** สำหรับไฟล์ขนาดใหญ่. ไลบรารียังมีข้อยกเว้นที่ละเอียดสำหรับการจัดการข้อผิดพลาดที่แข็งแรง, ผสานรวมอย่างราบรื่นกับเฟรมเวิร์ก logging ของ .NET, และมีอีเวนต์แสดงความคืบหน้าสำหรับการทำงานที่ใช้เวลานาน.

## ข้อกำหนดเบื้องต้น
- **Aspose.Zip สำหรับ .NET** – ดาวน์โหลดได้จาก [หน้าดาวน์โหลด Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- โฟลเดอร์ที่มีไฟล์ที่คุณต้องการบีบอัด. เส้นทางของโฟลเดอร์นี้จะถูกเก็บไว้ในตัวแปร `dataDir` (คุณจะตั้งค่าในขั้นตอนที่ 3).

## นำเข้า namespace
เพิ่ม namespace ที่จำเป็นเพื่อให้คอมไพเลอร์รู้ว่าจะหาคลาสที่เราจะใช้ได้จากที่ไหน

```csharp
using System;
using Aspose.Zip.Tar;
```

## วิธีสร้าง tar.lz archive – คู่มือขั้นตอนต่อขั้นตอน

### ขั้นตอน 1: บีบอัดไฟล์เดียว
คลาส `TarArchive` เป็นอ็อบเจกต์ระดับบนของ Aspose.Zip ที่แสดงถึงไฟล์ TAR หนึ่งไฟล์ในหน่วยความจำ  

**คำอธิบาย**

- `new TarArchive()` สร้างคอนเทนเนอร์ TAR ว่าง.  
- `CreateEntry` เพิ่มไฟล์ `alice29.txt` จาก `dataDir` ของคุณ.  
- `SaveLzipped` เขียน archive ไปยังดิสก์และใช้การบีบอัด LZ, ผลลัพธ์เป็น `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### ขั้นตอน 2: บีบอัดหลายไฟล์ใน archive เดียว
`CreateEntry` เพิ่มรายการไฟล์ใหม่เข้าไปใน archive. คุณสามารถเรียกใช้ซ้ำเพื่อรวมไฟล์ได้ตามต้องการ  

**คำอธิบาย**

- โค้ดทำตามรูปแบบเดียวกับขั้นตอน 1, แต่เพิ่มรายการที่สอง (`lcet10.txt`).  
- คุณสามารถเรียก `CreateEntry` ซ้ำได้ตามจำนวนที่ต้องการ; ไลบรารีจะจัดการโครงสร้าง TAR ภายในโดยอัตโนมัติ.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### ขั้นตอน 3: ระบุโฟลเดอร์เอกสารของคุณ
ตั้งค่า `dataDir` ให้เป็นเส้นทางโฟลเดอร์แบบเต็ม, เช่น `@"C:\MyFiles\"`. การเก็บโฟลเดอร์ไว้ในตัวแปรทำให้โค้ดสามารถนำกลับมาใช้ใหม่และบำรุงรักษาได้ง่ายขึ้น.

```csharp
string dataDir = "Your Document Directory";
```

## วิธีบีบอัดไฟล์ tar.lz ด้วย Aspose.Zip สำหรับ .NET?

สร้างอินสแตนซ์ `TarArchive`, เพิ่มไฟล์ต้นทางทุกไฟล์ด้วย `CreateEntry`, แล้วเรียก `SaveLzipped`. API จะจัดการบัฟเฟอร์สตรีมและการบีบอัด LZMA, ทำให้คุณได้ไฟล์ `*.tar.lz` ที่กะทัดรัดโดยไม่ต้องเขียนไฟล์กลางลงดิสก์.

## วิธีสร้าง tar.lz archive ด้วย Aspose.Zip สำหรับ .NET?

สร้างอ็อบเจกต์ `TarArchive`, ป้อนไฟล์ที่ต้องการผ่าน `CreateEntry`, และสุดท้ายเรียก `SaveLzipped`. เมธอดนี้จะเขียน archive ที่บีบอัดโดยตรงไปยังตำแหน่งเป้าหมาย, รองรับ archive ขนาดสูงสุด **2 GB** โดยไม่ต้องโหลดเนื้อหาทั้งหมดเข้าสู่หน่วยความจำ.

## ปัญหาที่พบบ่อย & การแก้ไข
| อาการ | สาเหตุที่เป็นไปได้ | วิธีแก้ |
|---------|--------------|-----|
| `FileNotFoundException` ขณะรันตัวอย่าง | `dataDir` ชี้ไปยังโฟลเดอร์ที่ไม่มีอยู่หรือชื่อไฟล์สะกดผิด | ตรวจสอบเส้นทางและชื่อไฟล์; ใช้ `Path.Combine` เพื่อความปลอดภัย. |
| ไฟล์ผลลัพธ์เป็น **0 KB** | เรียก `archive.SaveLzipped` ก่อนที่มีการเพิ่มรายการใด ๆ | ตรวจสอบให้มีการเรียก `CreateEntry` อย่างน้อยหนึ่งครั้งก่อน `SaveLzipped`. |
| การบีบอัดดูช้า | ไฟล์ขนาดใหญ่พร้อมบัฟเฟอร์ขนาดเริ่มต้น | พิจารณาประมวลผลไฟล์เป็นชิ้นส่วนหรือใช้ I/O แบบอะซิงโครนัสหากต้องการประสิทธิภาพสูง. |

## คำถามที่พบบ่อย

**Q:** ฉันสามารถบีบอัดไฟล์ขนาดใดก็ได้ด้วย Aspose.Zip สำหรับ .NET?  
A: ได้, ไลบรารีจัดการไฟล์ขนาดเล็กและขนาดใหญ่อย่างดี; สามารถประมวลผล archive ขนาดสูงสุด **2 GB** โดยไม่ต้องโหลด archive ทั้งหมดเข้าสู่หน่วยความจำ.

**Q:** โค้ดนี้เข้ากันได้กับเวอร์ชันล่าสุดของ Aspose.Zip หรือไม่?  
A: ตัวอย่างนี้ตั้งเป้าหมายที่เวอร์ชันปัจจุบัน; ควรอัปเดตแพ็กเกจ NuGet อย่างสม่ำเสมอเพื่อรับการแก้ไขบั๊กและฟีเจอร์ใหม่.

**Q:** มีข้อพิจารณาเรื่องลิขสิทธิ์หรือไม่?  
A: ต้องมีลิขสิทธิ์เชิงพาณิชย์สำหรับการใช้งานในผลิตภัณฑ์. ดูรายละเอียดลิขสิทธิ์ได้ที่ [เว็บไซต์ Aspose](https://purchase.aspose.com/buy).

**Q:** ฉันสามารถใช้ไลบรารีนี้ในโครงการเชิงพาณิชย์ได้หรือไม่?  
A: แน่นอน – เมื่อคุณมีลิขสิทธิ์ที่ถูกต้อง, สามารถฝังไลบรารีนี้ในแอปพลิเคชันเชิงพาณิชย์ใด ๆ ได้.

**Q:** จะหาความช่วยเหลือได้จากที่ไหนหากเจอปัญหา?  
A: เยี่ยมชม [ฟอรั่ม Aspose.Zip](https://forum.aspose.com/c/zip/37) เพื่อรับการสนับสนุนจากชุมชนและทีมงานอย่างเป็นทางการ.

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Zip สำหรับ .NET (รุ่นล่าสุด)  
**Author:** Aspose  

---



## บทเรียนที่เกี่ยวข้อง

- [สร้าง tar archive และเพิ่มไฟล์ลงใน tar ด้วย Aspose.Zip สำหรับ .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [วิธีบีบอัด tar และสร้าง TarBz2 ด้วย Aspose.Zip สำหรับ .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [เพิ่มไฟล์ลงใน tar และสร้าง tarxz archive ด้วย Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}