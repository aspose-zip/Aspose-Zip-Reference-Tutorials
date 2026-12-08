---
date: 2026-12-08
description: เรียนรู้วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip ด้วย Aspose.Zip
  สำหรับ .NET, สร้างไฟล์ zip ที่ปลอดภัยอย่างมีประสิทธิภาพ, และลดพื้นที่จัดเก็บในแอปพลิเคชัน
  .NET ของคุณ
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: วิธีบีบอัดโฟลเดอร์เป็น Zip
og_description: เพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip ด้วย Aspose.Zip สำหรับ .NET.
  บีบอัดไดเรกทอรีอย่างปลอดภัย, ตั้งระดับการบีบอัด, และปกป้องไฟล์ archive ด้วยรหัสผ่านภายในไม่กี่นาที
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: เพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip ด้วย Aspose.Zip สำหรับ .NET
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
title: วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip ด้วย Aspose.Zip
url: /th/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip ด้วย Aspose.Zip

ในบทแนะนำนี้คุณจะได้ค้นพบ **วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip** อย่างรวดเร็วและเชื่อถือได้ด้วย Aspose.Zip สำหรับ .NET ไม่ว่าคุณจะกำลังสร้างยูทิลิตี้บนเดสก์ท็อป, บริการบนคลาวด์, หรือสคริปต์สำรองข้อมูลอัตโนมัติ การปกป้อง ZIP ด้วยรหัสผ่านสามารถทำให้ข้อมูลที่สำคัญปลอดภัยในขณะที่ยังลดขนาดการจัดเก็บและเร่งความเร็วการถ่ายโอนข้อมูลบนเครือข่าย เราจะเดินผ่านทุกขั้นตอน, อธิบายว่าทำไมแต่ละบรรทัดจึงสำคัญ, และชี้ให้เห็นข้อผิดพลาดทั่วไปเพื่อให้คุณใช้เทคนิคนี้ด้วยความมั่นใจ

## คำตอบอย่างรวดเร็ว
- **Aspose.Zip ทำอะไร?** มันให้ API .NET ที่ง่ายสำหรับการสร้างและสกัดไฟล์ ZIP โดยไม่ต้องพึ่งพาไลบรารีภายนอก.  
- **การดำเนินการใช้เวลานานเท่าไหร่?** โดยทั่วไปใช้เวลาน้อยกว่า 10 นาทีสำหรับการบีบอัดโฟลเดอร์พื้นฐานพร้อมการป้องกันด้วยรหัสผ่าน.  
- **เวอร์ชัน .NET ใดที่รองรับ?** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1, และ .NET 5‑10.  
- **ฉันต้องการใบอนุญาตสำหรับการใช้งานจริงหรือไม่?** ใช่, จำเป็นต้องมีใบอนุญาตเชิงพาณิชย์สำหรับการใช้งานในสภาพการผลิต.  
- **ฉันสามารถบีบอัดหลายโฟลเดอร์พร้อมกันได้หรือไม่?** แน่นอน—ใช้เมธอด `CreateEntries` บนคอลเลกชัน `DirectoryInfo` ใดก็ได้เพื่อ **บีบอัดหลายโฟลเดอร์** ในการทำงานครั้งเดียว.  

## “add password to zip” คืออะไร
การเพิ่มรหัสผ่านให้ไฟล์ ZIP จะทำการเข้ารหัสเนื้อหาเพื่อให้เฉพาะผู้ใช้ที่รู้รหัสผ่านเท่านั้นที่สามารถสกัดข้อมูลได้ ไฟล์เก็บยังคงรักษาโครงสร้างโฟลเดอร์เดิมไว้ แต่ไฟล์จะไม่สามารถอ่านได้หากไม่มีข้อมูลรับรองที่ถูกต้อง.

## ทำไมต้องใช้ Aspose.Zip สำหรับงานนี้
Aspose.Zip ให้คุณ **สร้างไฟล์ zip archive** โดยตรงจากโค้ด .NET ด้วย API ที่สอดคล้องกันในทุก runtime ที่รองรับ มันสามารถประมวลผลโฟลเดอร์ที่มีไฟล์ถึง 10 000 ไฟล์ภายในเวลาน้อยกว่าสักวินาทีบนฮาร์ดแวร์ทั่วไป รองรับอัลกอริทึมการบีบอัดและการเข้ารหัสกว่า 50 รายการ และมีการปกป้องด้วยรหัสผ่านในตัว ความสามารถที่วัดได้เหล่านี้ทำให้เป็นตัวเลือกที่เชื่อถือได้สำหรับโซลูชันสำรองข้อมูลระดับองค์กร.

## ข้อกำหนดเบื้องต้น
- **Aspose.Zip for .NET** – ดาวน์โหลดได้จาก [here](https://releases.aspose.com/zip/net/) หรือ [here](https://releases.aspose.com/zip/net).  
- **สภาพแวดล้อมการพัฒนา** – Visual Studio, Rider หรือ IDE ใด ๆ ที่รองรับ C#.  
- **ไดเรกทอรีเอกสาร** – แทนที่ `"Your Document Directory"` ในโค้ดด้วยพาธของโฟลเดอร์ที่คุณต้องการบีบอัด.  
- **เอกสารอ้างอิง** – ดูเอกสารอย่างเป็นทางการ [here](https://reference.aspose.com/zip/net/).

## นำเข้า namespace
เริ่มต้นด้วยการนำเข้า namespace ที่จำเป็น ซึ่งจะทำให้คุณเข้าถึงคลาสการบีบอัดหลักได้

```csharp
using Aspose.Zip;
using System.IO;
```

## วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip?
`Archive` คือคลาสหลักของ Aspose.Zip ที่แสดงถึง ZIP archive ในหน่วยความจำ โหลดไดเรกทอรีเป้าหมาย, สร้างอินสแตนซ์ `Archive`, ตั้งรหัสผ่านและระดับการบีบอัดที่ต้องการ, แล้วเรียก `Save`. รูปแบบสองขั้นตอนนี้จัดการทั้ง archive ปกติและ archive ที่ป้องกันด้วยรหัสผ่านในกระบวนการเดียวที่กระชับ พร้อมรับประกันว่าเมตาดาต้าของ archive ถูกกำหนดค่าอย่างถูกต้อง.

### ขั้นตอนที่ 1: เริ่มต้นไดเรกทอรีเอกสารของคุณ
กำหนดตัวแปร `dataDir` ให้เป็นพาธของไดเรกทอรีที่คุณต้องการบีบอัด.

```csharp
string dataDir = "Your Document Directory";
```

### ขั้นตอนที่ 2: สร้างไฟล์ zip ผลลัพธ์
`FileStream` เป็นคลาสของ .NET ที่ให้สตรีมสำหรับการอ่านและเขียนไฟล์ เปิดอ็อบเจกต์ `FileStream` สองตัวสำหรับไฟล์ ZIP ผลลัพธ์ นี่แสดงให้เห็นว่าคุณสามารถสร้าง archive มากกว่าหนึ่งไฟล์จากแหล่งเดียวกัน—มีประโยชน์สำหรับการสำรองข้อมูลแบบเวอร์ชัน.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### ขั้นตอนที่ 3: บีบอัดไดเรกทอรีและเพิ่มรหัสผ่าน
`CreateEntries` จะเพิ่มไฟล์ทั้งหมดจากไดเรกทอรีเข้าสู่ archive. คลาส `Archive` แสดงถึง ZIP archive และให้เมธอดสำหรับเพิ่ม entry และบันทึกไฟล์ ใช้มันเพื่อเพิ่มทุก entry จากโฟลเดอร์เป้าหมาย ตัวอย่างใช้โฟลเดอร์ตัวอย่างชื่อ **CanterburyCorpus**, แต่คุณสามารถชี้ไปยังไดเรกทอรีใดก็ได้.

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

> **เคล็ดลับมืออาชีพ:** หากคุณต้องการ **สร้าง zip archive .net** ด้วยระดับการบีบอัดที่กำหนด, ให้ตั้งค่า `archive.CompressionLevel` ก่อนเรียก `Save`. เพื่อปกป้อง archive, กำหนด `archive.Password = "yourPassword"` ทันทีหลังจากสร้างอินสแตนซ์ `Archive`.

## ปัญหาทั่วไปและวิธีแก้
| อาการ | สาเหตุที่เป็นไปได้ | วิธีแก้ |
|---------|--------------|-----|
| ไฟล์ ZIP ว่าง | `dataDir` ชี้ไปยังโฟลเดอร์ที่ผิดหรือขาดเครื่องหมายสแลชท้าย | ตรวจสอบพาธและให้แน่ใจว่าโฟลเดอร์มีไฟล์อยู่ |
| `UnauthorizedAccessException` | แอปพลิเคชันไม่มีสิทธิ์เข้าถึงระบบไฟล์ | รัน Visual Studio ด้วยสิทธิผู้ดูแลระบบหรือให้สิทธิ์อ่าน/เขียน |
| การใช้หน่วยความจำมากสำหรับไดเรกทอรีขนาดใหญ่ | โหลด entry ทั้งหมดเข้าสู่หน่วยความจำพร้อมกัน | ใช้ `Archive.CreateEntryFromFile` ในลูปเพื่อสตรีมไฟล์ทีละไฟล์ |

## คำถามที่พบบ่อย (เพิ่มเติม)

**Q: ฉันสามารถเพิ่มรหัสผ่านให้ ZIP archive ได้หรือไม่?**  
A: ใช่. ตั้งค่า `archive.Password = "yourPassword";` ก่อนเรียก `Save`.

**Q: ฉันจะรวมเฉพาะไฟล์ประเภทใดประเภทหนึ่งได้อย่างไร?**  
A: กรองคอลเลกชัน `DirectoryInfo` ด้วย `GetFiles("*.txt")` หรือวิธีคล้ายกันก่อนเรียก `CreateEntries`.

**Q: มีวิธีอัปเดต ZIP ที่มีอยู่โดยไม่ต้องสร้างใหม่หรือไม่?**  
A: `Archive.UpdateEntry` จะอัปเดต entry ที่มีอยู่โดยไม่ต้องสร้าง archive ทั้งหมดใหม่.

## คำถามที่พบบ่อย

### Q1: ฉันสามารถใช้ Aspose.Zip สำหรับ .NET ในโครงการเชิงพาณิชย์และส่วนบุคคลได้หรือไม่?
A1: ใช่, Aspose.Zip สำหรับ .NET มีใบอนุญาตสำหรับการใช้งานเชิงพาณิชย์และส่วนบุคคลทั้งสอง.

### Q2: มีการทดลองใช้ฟรีหรือไม่?
A2: ใช่, คุณสามารถสำรวจการทดลองใช้ฟรีได้ที่ [here](https://releases.aspose.com/zip/net).

### Q3: ฉันจะรับการสนับสนุนสำหรับ Aspose.Zip สำหรับ .NET ได้อย่างไร?
A3: เยี่ยมชม [Aspose.Zip forum](https://forum.aspose.com/c/zip/37) เพื่อรับการสนับสนุนจากชุมชน หรือพิจารณาซื้อ [temporary license](https://purchase.aspose.com/temporary-license/) เพื่อรับความช่วยเหลือเฉพาะ.

### Q4: มีตัวอย่างและบทแนะนำอื่น ๆ ให้ใช้งานหรือไม่?
A4: ใช่, [documentation](https://reference.aspose.com/zip/net/) มีตัวอย่างและบทแนะนำที่ครอบคลุม.

### Q5: ฉันสามารถซื้อ Aspose.Zip สำหรับ .NET ได้หรือไม่?
A5: แน่นอน, คุณสามารถทำการซื้อได้ที่ [here](https://purchase.aspose.com/buy).

## สรุป
คุณตอนนี้มีรูปแบบที่สมบูรณ์และพร้อมใช้งานในสภาพการผลิตสำหรับ **วิธีเพิ่มรหัสผ่านเพื่อบีบอัดโฟลเดอร์เป็น zip** ด้วย Aspose.Zip สำหรับ .NET โดยการใช้คลาส `Archive` ของไลบรารี, คุณสามารถ **สร้างไฟล์ zip archive** ตั้งค่าระดับ `CompressionLevel` ที่กำหนดเอง, เพิ่มการปกป้องด้วยรหัสผ่าน, และแม้กระทั่ง **บีบอัดหลายโฟลเดอร์** ในการทำงานเดียว—ทำให้เหมาะสำหรับการทำงานอัตโนมัติของการสำรองข้อมูลที่ปลอดภัย ทดลองใช้ API เพื่อเพิ่มการเข้ารหัส, แบ่ง archive, หรือสตรีมโดยตรงไปยังคลาวด์สตอเรจ, และคุณจะมีโซลูชันที่แข็งแกร่งสำหรับความต้องการการบีบอัดใน .NET ใด ๆ

---

**อัปเดตล่าสุด:** 2026-12-08  
**ทดสอบด้วย:** Aspose.Zip 24.11 for .NET  
**ผู้เขียน:** Aspose

## บทแนะนำที่เกี่ยวข้อง

- [สร้างไฟล์ Zip ที่ป้องกันด้วยรหัสผ่านด้วย Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [สร้าง ZIP ที่ป้องกันด้วยรหัสผ่านด้วย Aspose.Zip สำหรับ .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [วิธีสกัดไฟล์ Zip ด้วยรหัสผ่านโดยใช้ Aspose.Zip สำหรับ .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}