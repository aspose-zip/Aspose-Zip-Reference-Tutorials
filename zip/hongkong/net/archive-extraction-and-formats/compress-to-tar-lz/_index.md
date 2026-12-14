---
date: 2026-12-14
description: 了解如何使用 Aspose.Zip for .NET API 將檔案加入 tar 壓縮檔，並建立 tar.lz 檔案，涵蓋單一檔案與多檔案情境，並提供清晰範例。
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
linktitle: 壓縮為 TarLz
og_description: 了解如何使用 Aspose.Zip for .NET 將檔案加入 tar 壓縮檔並產生 tar.lz 壓縮檔。本指南示範單一檔案與多檔案範例，說明前置條件與疑難排解技巧。
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: 使用 Aspose.Zip for .NET 將檔案加入 tar 壓縮檔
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
title: 使用 Aspose.Zip for .NET 將檔案加入 tar 壓縮檔
url: /zh-hant/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 使用 Aspose.Zip for .NET 將檔案新增至 tar 壓縮檔

在現代 .NET 開發中，您常常需要 **將檔案新增至 tar 壓縮檔** 並進行壓縮，以減少部署大小與網路傳輸時間。無論是備份、為雲端上傳打包資源，或是建立發行套件，tar.lz 壓縮檔都能同時提供簡易的檔案分組與高壓縮比的 LZ 壓縮。本教學將帶您一步步完成使用 Aspose.Zip for .NET 的乾淨、可投入生產環境的實作。

## 快速回答
- **應該使用哪個函式庫？** Aspose.Zip for .NET。  
- **實作需要多久時間？** 基本範例大約 5‑10 分鐘。  
- **需要授權嗎？** 免費試用可用於測試；正式環境需購買商業授權。  
- **支援哪些 .NET 版本？** .NET Framework 4.5 以上、.NET Core 3.1 以上、.NET 5/6/7。  
- **可以一次壓縮多個檔案嗎？** 可以 — 在儲存前加入更多條目即可。

## 如何使用 Aspose.Zip for .NET 將檔案新增至 tar 壓縮檔？

載入來源檔案，建立 `TarArchive` 實例，使用 `CreateEntry` 為每個檔案新增條目，最後呼叫 `SaveLzipped` 完成。`TarArchive` 類別代表可容納多個檔案的 TAR 容器。`CreateEntry` 方法會將檔案條目加入壓縮檔。函式庫會在內部建構 TAR 結構並套用 LZMA 壓縮，只需幾行程式碼即可產生單一的 `*.tar.lz` 檔案。此方式在 Windows、Linux 與 macOS 上皆可一致運作，且不需任何原生相依性。

## 什麼是 tar.lz 壓縮？

`tar.lz` 是使用 LZMA 演算法（常稱 **LZ**）壓縮的 TAR 壓縮檔。它結合了 TAR 簡易的檔案分組功能與 LZ 高壓縮比的特性，特別適合備份檔案、套件發佈或任何對頻寬有要求的情境。

## 為什麼使用 Aspose.Zip for .NET？

Aspose.Zip 提供純受管理、跨平台的解決方案，可建立 TAR、ZIP 與基於 LZ 的壓縮檔，無需外部工具，支援 **35+ 種壓縮格式**，在大型檔案上可達 **30 %** 的更佳壓縮率。函式庫亦提供詳細的例外資訊以利錯誤處理，能順利整合至 .NET 日誌框架，並提供長時間作業的進度事件。

## 前置條件
- **Aspose.Zip for .NET** 函式庫 – 從 [Aspose.Zip .NET 下載頁面](https://releases.aspose.com/zip/net/) 下載。  
- 包含欲壓縮檔案的資料夾。此資料夾路徑會存於 `dataDir` 變數（將在第 3 步設定）。

## 匯入命名空間
加入必要的命名空間，讓編譯器知道要使用哪些類別。

```csharp
using System;
using Aspose.Zip.Tar;
```

## 建立 tar.lz 壓縮檔的逐步指南

### 步驟 1：壓縮單一檔案
`TarArchive` 類別是 Aspose.Zip 的最高層物件，代表記憶體中的單一 TAR 檔案。

**說明**

- `new TarArchive()` 會建立一個空的 TAR 容器。  
- `CreateEntry` 會將 `dataDir` 中的 `alice29.txt` 檔案加入。  
- `SaveLzipped` 會將壓縮檔寫入磁碟並套用 LZ 壓縮，產生 `archive.tar.lz`。

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 步驟 2：在同一壓縮檔中壓縮多個檔案
`CreateEntry` 會將新檔案條目加入壓縮檔。您可以重複呼叫它以打包任意數量的檔案。

**說明**

- 程式碼與步驟 1 相同，但加入第二個條目 (`lcet10.txt`)。  
- 您可以依需求多次呼叫 `CreateEntry`；函式庫會自動維護內部的 TAR 結構。

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 步驟 3：指定文件目錄
將 `dataDir` 設為完整的資料夾路徑，例如 `@"C:\MyFiles\"`。將目錄存於變數中可提升程式碼的可重用性與維護性。

```csharp
string dataDir = "Your Document Directory";
```

## 如何使用 Aspose.Zip for .NET 壓縮 tar.lz 檔案？

實例化 `TarArchive`，使用 `CreateEntry` 加入所有來源檔案，最後呼叫 `SaveLzipped`。API 會處理串流緩衝與 LZMA 壓縮，讓您在不產生中間檔案的情況下取得緊湊的 `*.tar.lz` 檔案。

## 如何使用 Aspose.Zip for .NET 建立 tar.lz 壓縮檔？

建立 `TarArchive` 物件，透過 `CreateEntry` 注入所需檔案，最後呼叫 `SaveLzipped`。此方法會直接將壓縮檔寫入目標位置，支援最高 **2 GB** 的壓縮檔而不必將整個內容載入記憶體。

## 常見問題與除錯

| 症狀 | 可能原因 | 解決方法 |
|------|----------|----------|
| `FileNotFoundException` 在執行範例時發生 | `dataDir` 指向不存在的資料夾或檔名拼寫錯誤 | 確認路徑與檔名；建議使用 `Path.Combine` 以確保安全。 |
| 輸出檔案為 **0 KB** | `archive.SaveLzipped` 在加入任何條目之前被呼叫 | 確保在呼叫 `SaveLzipped` 前至少有一次 `CreateEntry`。 |
| 壓縮速度似乎很慢 | 預設緩衝區大小處理大型檔案 | 若效能關鍵，可考慮分塊處理檔案或使用非同步 I/O。 |

## 常見問與答

**Q:** 我可以使用 Aspose.Zip for .NET 壓縮任意大小的檔案嗎？  
**A:** 可以，函式庫能處理小檔案與極大檔案；可處理最高 **2 GB** 的壓縮檔而不需將整個檔案載入記憶體。

**Q:** 此程式碼與最新的 Aspose.Zip 版本相容嗎？  
**A:** 範例針對目前版本；請持續更新 NuGet 套件以取得錯誤修正與新功能。

**Q:** 有授權方面的考量嗎？  
**A:** 正式環境需購買商業授權。詳情請參考 [Aspose 官方網站](https://purchase.aspose.com/buy) 的授權說明。

**Q:** 我可以在商業專案中使用嗎？  
**A:** 當然可以 — 只要取得有效授權，即可將函式庫嵌入任何商業應用程式。

**Q:** 若遇到問題，該向哪裡尋求協助？  
**A:** 前往 [Aspose.Zip 論壇](https://forum.aspose.com/c/zip/37) 取得社群支援與官方協助。

**最後更新：** 2026-12-14  
**測試環境：** Aspose.Zip for .NET (latest release)  
**作者：** Aspose  

## 相關教學

- [使用 Aspose.Zip for .NET 建立 tar 壓縮檔並新增檔案至 tar](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [如何使用 Aspose.Zip for .NET 壓縮 tar 並建立 TarBz2](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [使用 Aspose.Zip 新增檔案至 tar 並建立 tarxz 壓縮檔](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}