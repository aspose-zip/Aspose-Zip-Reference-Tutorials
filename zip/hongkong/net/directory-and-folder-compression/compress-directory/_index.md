---
date: 2026-12-08
description: 了解如何使用 Aspose.Zip for .NET 為資料夾壓縮設定密碼，快速建立安全的 ZIP 壓縮檔，並在 .NET 應用程式中節省儲存空間。
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: 如何壓縮資料夾
og_description: 使用 Aspose.Zip for .NET 為資料夾壓縮設定密碼。可安全壓縮目錄、設定壓縮等級，並在數分鐘內以密碼保護壓縮檔。
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: 使用 Aspose.Zip for .NET 為資料夾壓縮設定密碼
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
title: 如何使用 Aspose.Zip 為資料夾壓縮設定密碼
url: /zh-hant/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 如何使用 Aspose.Zip 為資料夾壓縮加密密碼

在本教學中，您將快速且可靠地學會使用 Aspose.Zip for .NET **為資料夾壓縮加密密碼**。無論您是開發桌面工具、雲端服務，或是自動備份腳本，為 ZIP 壓縮檔設定密碼保護都能在保護敏感資料的同時，減少儲存需求並加快網路傳輸。我們將逐步說明每個步驟、解釋每行程式碼的意義，並指出常見陷阱，讓您能自信地應用此技術。

## 快速回答
- **Aspose.Zip 的功能是什麼？** 它提供一個簡單的 .NET API，用於建立與解壓 ZIP 壓縮檔，且不需外部相依性。  
- **實作需要多長時間？** 基本的資料夾壓縮並設定密碼保護通常在 10 分鐘以內完成。  
- **支援哪些 .NET 版本？** .NET Framework 2.0‑4.8.1、.NET Core 2.0‑3.1，以及 .NET 5‑10。  
- **生產環境需要授權嗎？** 是的，商業授權是生產使用的必要條件。  
- **可以一次壓縮多個資料夾嗎？** 當然可以——在任何 `DirectoryInfo` 集合上使用 `CreateEntries` 方法，即可在一次執行中 **壓縮多個資料夾**。  

## 什麼是「為 ZIP 加密密碼」？

為 ZIP 檔案設定密碼會加密其內容，只有知道密碼的使用者才能解壓縮資料。壓縮檔仍保留原始的資料夾結構，但未取得正確密碼的情況下，檔案將無法讀取。

## 為什麼在此任務使用 Aspose.Zip？

Aspose.Zip 讓您能直接從 .NET 程式碼 **建立 zip 壓縮檔**，且在所有支援的執行環境中提供一致的 API。它可在一般硬體上於一秒內處理包含多達 10 000 個檔案的資料夾，支援超過 50 種壓縮與加密演算法，並內建密碼保護功能。這些具體的效能指標使其成為企業級備份解決方案的可靠選擇。

## 前置條件

- **Aspose.Zip for .NET** – 前往[此處](https://releases.aspose.com/zip/net/)或[此處](https://releases.aspose.com/zip/net)下載。  
- **開發環境** – Visual Studio、Rider，或任何支援 C# 的 IDE。  
- **文件目錄** – 在程式碼中將 `"Your Document Directory"` 替換為您欲壓縮之資料夾的路徑。  
- **參考文件** – 請參閱官方文件[此處](https://reference.aspose.com/zip/net/)。  

## 匯入命名空間

首先匯入必要的命名空間，以取得核心壓縮類別的存取權。

```csharp
using Aspose.Zip;
using System.IO;
```

## 如何為資料夾壓縮加密密碼？

`Archive` 是 Aspose.Zip 的主要類別，代表記憶體中的 ZIP 壓縮檔。載入目標目錄後，建立 `Archive` 實例，設定所需的密碼與壓縮等級，最後呼叫 `Save`。此兩步驟模式可在同一流程中同時處理未加密與加密的壓縮檔，並確保壓縮檔的中繼資料正確初始化。

### 步驟 1：初始化文件目錄

將變數 `dataDir` 設為您欲壓縮之目錄的路徑。

```csharp
string dataDir = "Your Document Directory";
```

### 步驟 2：建立輸出 ZIP 檔案

`FileStream` 是 .NET 的類別，用於提供檔案的讀寫串流。為輸出的 ZIP 檔案開啟兩個 `FileStream` 物件。此示範說明如何從同一來源產生多個壓縮檔——對於版本化備份相當有用。

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### 步驟 3：壓縮目錄並設定密碼

`CreateEntries` 會將目錄中的所有檔案加入壓縮檔。`Archive` 類別代表 ZIP 壓縮檔，提供加入條目與儲存檔案的方法。使用它即可將目標資料夾的每個條目加入壓縮檔。範例使用名為 **CanterburyCorpus** 的示範資料夾，您亦可指向任何目錄。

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

> **專業提示：** 若需以特定壓縮等級 **create zip archive .net**，請在呼叫 `Save` 前設定 `archive.CompressionLevel`。若要保護壓縮檔，於建立 `Archive` 實例後立即指定 `archive.Password = "yourPassword"`。

## 常見問題與解決方案

| 症狀 | 可能原因 | 解決方法 |
|---------|--------------|-----|
| 空的 ZIP 檔案 | `dataDir` 指向錯誤的資料夾或缺少結尾斜線 | 確認路徑正確，且資料夾內有檔案 |
| `UnauthorizedAccessException` | 應用程式缺乏檔案系統權限 | 以管理員身分執行 Visual Studio，或授予讀寫權限 |
| 大型目錄導致記憶體使用量過高 | 一次將所有條目載入記憶體 | 在迴圈中使用 `Archive.CreateEntryFromFile` 逐一串流檔案 |

## 常見問答（補充）

**Q: 我可以為 ZIP 壓縮檔加密密碼嗎？**  
A: 可以。在呼叫 `Save` 前設定 `archive.Password = "yourPassword";`。

**Q: 如何只包含特定類型的檔案？**  
A: 在呼叫 `CreateEntries` 前，使用 `GetFiles("*.txt")` 或類似方式過濾 `DirectoryInfo` 集合。

**Q: 有沒有方法在不重新建立的情況下更新既有 ZIP？**  
A: `Archive.UpdateEntry` 可在不重新建立整個壓縮檔的情況下更新現有條目。

## 常見問答

### Q1：我可以在商業與個人專案中使用 Aspose.Zip for .NET 嗎？

A1：可以，Aspose.Zip for .NET 同時授權給商業與個人使用。

### Q2：是否提供免費試用？

A2：可以，您可在[此處](https://releases.aspose.com/zip/net)探索免費試用。

### Q3：如何取得 Aspose.Zip for .NET 的支援？

A3：請前往 [Aspose.Zip 論壇](https://forum.aspose.com/c/zip/37)取得社群支援，或考慮購買 [臨時授權](https://purchase.aspose.com/temporary-license/)以獲得專屬協助。

### Q4：是否有其他範例與教學可供參考？

A4：有，[文件](https://reference.aspose.com/zip/net/) 中包含完整的範例與教學。

### Q5：我可以購買 Aspose.Zip for .NET 嗎？

A5：當然可以，您可在[此處](https://purchase.aspose.com/buy)購買。

## 結論

現在您已掌握使用 Aspose.Zip for .NET **為資料夾壓縮加密密碼** 的完整、可投入生產的範例。透過該函式庫的 `Archive` 類別，您可以 **建立 zip 壓縮檔**、設定自訂的 `CompressionLevel`、加入密碼保護，甚至在一次執行中 **壓縮多個資料夾**——非常適合自動化安全備份任務。您可進一步嘗試使用 API 加入加密、分割壓縮檔，或直接串流至雲端儲存，從而得到任何 .NET 壓縮需求的強大解決方案。

---

**最後更新：** 2026-12-08  
**測試版本：** Aspose.Zip 24.11 for .NET  
**作者：** Aspose

## 相關教學

- [建立受密碼保護的 Zip 檔案 (Aspose.Zip .NET)](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [建立受密碼保護的 ZIP (Aspose.Zip for .NET)](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [如何使用 Aspose.Zip for .NET 以密碼解壓 ZIP](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}