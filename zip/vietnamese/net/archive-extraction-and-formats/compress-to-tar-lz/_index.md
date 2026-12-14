---
date: 2026-12-14
description: Tìm hiểu cách thêm tệp vào kho lưu trữ tar và tạo tệp tar.lz bằng API
  Aspose.Zip for .NET, bao gồm các kịch bản một tệp và nhiều tệp với các ví dụ rõ
  ràng.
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
linktitle: Nén sang TarLz
og_description: Tìm hiểu cách thêm tệp vào kho lưu trữ tar và tạo kho lưu trữ tar.lz
  bằng Aspose.Zip for .NET. Hướng dẫn trình bày các ví dụ một tệp và nhiều tệp, các
  yêu cầu trước, và mẹo khắc phục sự cố.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Thêm tệp vào kho lưu trữ tar bằng Aspose.Zip for .NET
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
title: Thêm tệp vào kho lưu trữ tar bằng Aspose.Zip for .NET
url: /vi/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Thêm tệp vào tar archive với Aspose.Zip cho .NET

Trong phát triển .NET hiện đại, bạn thường cần **thêm tệp vào tar archive** và nén chúng để giảm kích thước triển khai và thời gian truyền mạng. Cho dù bạn đang chuẩn bị sao lưu, gói các tài nguyên để tải lên đám mây, hoặc tạo gói phân phối, tar.lz archive cung cấp cho bạn ưu điểm của cả hai: nhóm tệp đơn giản cộng với nén LZ tỷ lệ cao. Hướng dẫn này sẽ đưa bạn qua một triển khai sạch sẽ, sẵn sàng cho môi trường production bằng cách sử dụng Aspose.Zip cho .NET.

## Câu trả lời nhanh
- **Thư viện nào tôi nên sử dụng?** Aspose.Zip for .NET.  
- **Thời gian thực hiện khoảng bao lâu?** Khoảng 5‑10 phút cho một ví dụ cơ bản.  
- **Tôi có cần giấy phép không?** Bản dùng thử miễn phí hoạt động cho việc thử nghiệm; giấy phép thương mại cần thiết cho môi trường production.  
- **Các phiên bản .NET nào được hỗ trợ?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Tôi có thể nén nhiều tệp cùng lúc không?** Có – chỉ cần thêm nhiều mục hơn trước khi lưu.

## Cách thêm tệp vào tar archive bằng Aspose.Zip cho .NET?

Tải các tệp nguồn của bạn, tạo một thể hiện `TarArchive`, thêm mỗi tệp bằng `CreateEntry`, và hoàn thành bằng cách gọi `SaveLzipped`. Lớp `TarArchive` đại diện cho một container TAR có thể chứa nhiều tệp. Phương thức `CreateEntry` thêm một mục tệp vào archive. Thư viện xây dựng cấu trúc TAR và áp dụng nén LZMA nội bộ, tạo ra một tệp `*.tar.lz` duy nhất chỉ trong vài dòng mã. Điều này hoạt động nhất quán trên Windows, Linux và macOS mà không cần bất kỳ phụ thuộc gốc nào.

## Tar.lz compression là gì?

`tar.lz` là một tar archive đã được nén bằng thuật toán LZMA (thường được gọi đơn giản là **LZ**). Nó kết hợp sự đơn giản của việc nhóm tệp của TAR với tỷ lệ nén cao của LZ, làm cho nó lý tưởng cho các tệp sao lưu, phân phối gói, hoặc bất kỳ kịch bản nào mà băng thông quan trọng.

## Tại sao nên sử dụng Aspose.Zip cho .NET?

Aspose.Zip cung cấp một giải pháp thuần managed, đa nền tảng tạo TAR, ZIP và các archive dựa trên LZ mà không cần công cụ bên ngoài, hỗ trợ **hơn 35 định dạng archive**, và mang lại tới **30 % nén tốt hơn** trên các tệp lớn. Thư viện còn cung cấp các ngoại lệ chi tiết để xử lý lỗi mạnh mẽ, tích hợp mượt mà với các framework logging của .NET, và cung cấp các sự kiện tiến độ cho các thao tác kéo dài.

## Yêu cầu trước
- **Aspose.Zip for .NET** library – tải xuống từ [trang tải Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Một thư mục chứa các tệp bạn muốn nén. Đường dẫn tới thư mục này sẽ được lưu trong biến `dataDir` (bạn sẽ thiết lập nó ở Bước 3).

## Nhập không gian tên
Thêm các không gian tên cần thiết để trình biên dịch biết nơi tìm các lớp chúng ta sẽ sử dụng.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Cách tạo tar.lz archive – hướng dẫn từng bước

### Bước 1: nén một tệp duy nhất
Lớp `TarArchive` là đối tượng cấp cao nhất của Aspose.Zip đại diện cho một tệp TAR duy nhất trong bộ nhớ.  

**Giải thích**

- `new TarArchive()` tạo một container TAR trống.  
- `CreateEntry` thêm tệp `alice29.txt` từ `dataDir` của bạn.  
- `SaveLzipped` ghi archive ra đĩa và áp dụng nén LZ, tạo ra `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Bước 2: nén nhiều tệp trong một archive
`CreateEntry` thêm một mục tệp mới vào archive. Bạn có thể gọi nó nhiều lần để gói bao nhiêu tệp tùy thích.  

**Giải thích**

- Mã theo cùng mẫu như Bước 1, nhưng thêm một mục thứ hai (`lcet10.txt`).  
- Bạn có thể lặp lại `CreateEntry` bao nhiêu lần cần thiết; thư viện tự động duy trì cấu trúc TAR nội bộ.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Bước 3: chỉ định thư mục tài liệu của bạn
Đặt `dataDir` thành đường dẫn thư mục đầy đủ, ví dụ, `@"C:\MyFiles\"`. Giữ thư mục trong một biến giúp mã tái sử dụng và dễ bảo trì hơn.

```csharp
string dataDir = "Your Document Directory";
```

## Cách nén tệp tar.lz với Aspose.Zip cho .NET?

Khởi tạo một `TarArchive`, thêm mọi tệp nguồn bằng `CreateEntry`, sau đó gọi `SaveLzipped`. API xử lý bộ đệm luồng và nén LZMA, vì vậy bạn nhận được một tệp `*.tar.lz` gọn gàng mà không cần ghi các tệp trung gian ra đĩa.

## Cách tạo tar.lz archive bằng Aspose.Zip cho .NET?

Tạo một đối tượng `TarArchive`, cung cấp các tệp mong muốn qua `CreateEntry`, và cuối cùng gọi `SaveLzipped`. Phương thức này ghi archive nén trực tiếp tới vị trí đích, hỗ trợ các archive lên tới **2 GB** mà không tải toàn bộ nội dung vào bộ nhớ.

## Các lỗi thường gặp & khắc phục

| Triệu chứng | Nguyên nhân khả dĩ | Cách khắc phục |
|------------|---------------------|----------------|
| `FileNotFoundException` khi chạy mẫu | `dataDir` trỏ tới thư mục không tồn tại hoặc tên tệp bị sai | Xác minh đường dẫn và tên tệp; sử dụng `Path.Combine` để an toàn. |
| Tệp đầu ra có kích thước **0 KB** | `archive.SaveLzipped` được gọi trước khi có bất kỳ mục nào được thêm | Đảm bảo có ít nhất một lời gọi `CreateEntry` trước `SaveLzipped`. |
| Quá trình nén có vẻ chậm | Các tệp lớn với kích thước bộ đệm mặc định | Xem xét xử lý tệp theo khối hoặc sử dụng I/O bất đồng bộ nếu hiệu năng quan trọng. |

## Câu hỏi thường gặp

**Q:** Tôi có thể nén tệp có kích thước bất kỳ bằng Aspose.Zip cho .NET không?  
A: Có, thư viện xử lý cả tệp nhỏ và rất lớn; nó có thể xử lý các archive lên tới **2 GB** mà không tải toàn bộ archive vào bộ nhớ.

**Q:** Mã có tương thích với phiên bản Aspose.Zip mới nhất không?  
A: Mẫu này nhắm vào phiên bản hiện tại; luôn cập nhật gói NuGet để có các bản sửa lỗi và tính năng mới.

**Q:** Có các lưu ý về giấy phép không?  
A: Giấy phép thương mại cần thiết cho việc sử dụng trong môi trường production. Xem chi tiết giấy phép trên [trang web Aspose](https://purchase.aspose.com/buy).

**Q:** Tôi có thể sử dụng điều này trong dự án thương mại không?  
A: Chắc chắn – sau khi có giấy phép hợp lệ, bạn có thể nhúng thư viện vào bất kỳ ứng dụng thương mại nào.

**Q:** Tôi có thể nhận hỗ trợ nếu gặp vấn đề không?  
A: Truy cập [diễn đàn Aspose.Zip](https://forum.aspose.com/c/zip/37) để được cộng đồng và hỗ trợ chính thức giúp đỡ.

---

**Cập nhật lần cuối:** 2026-12-14  
**Kiểm tra với:** Aspose.Zip for .NET (bản phát hành mới nhất)  
**Tác giả:** Aspose  

---

## Hướng dẫn liên quan

- [Tạo tar archive và thêm tệp vào tar bằng Aspose.Zip cho .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Cách nén tar và tạo TarBz2 bằng Aspose.Zip cho .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Thêm tệp vào tar và tạo tarxz archive bằng Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}