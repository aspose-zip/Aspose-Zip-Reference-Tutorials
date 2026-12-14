---
date: 2026-12-14
description: 了解如何使用 Aspose.Zip for .NET API 将文件添加到 tar 存档并创建 tar.lz 文件，涵盖单文件和多文件场景，并提供清晰示例。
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
linktitle: 压缩为 TarLz
og_description: 了解如何使用 Aspose.Zip for .NET 将文件添加到 tar 存档并生成 tar.lz 存档。本指南展示单文件和多文件示例、前提条件以及故障排除技巧。
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: 使用 Aspose.Zip for .NET 将文件添加到 tar 存档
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
title: 使用 Aspose.Zip for .NET 将文件添加到 tar 存档
url: /zh/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# 将文件添加到 tar 存档 使用 Aspose.Zip for .NET

在现代 .NET 开发中，您经常需要**将文件添加到 tar 存档**并进行压缩，以减少部署体积和网络传输时间。无论是准备备份、为云上传打包资源，还是创建分发包，tar.lz 存档都能兼顾两者优势：简单的文件分组加上高比率的 LZ 压缩。本教程将带您通过使用 Aspose.Zip for .NET 的干净、可投入生产的实现过程。

## 快速答案
- **我应该使用哪个库？** Aspose.Zip for .NET.  
- **实现需要多长时间？** 大约 5‑10 分钟即可完成基本示例。  
- **我需要许可证吗？** 免费试用可用于测试；生产环境需要商业许可证。  
- **支持哪些 .NET 版本？** .NET Framework 4.5+、.NET Core 3.1+、.NET 5/6/7。  
- **我可以一次压缩多个文件吗？** 可以——只需在保存前添加更多条目。

## 如何使用 Aspose.Zip for .NET 将文件添加到 tar 存档？

加载您的源文件，创建一个 `TarArchive` 实例，使用 `CreateEntry` 添加每个文件，最后调用 `SaveLzipped` 完成。`TarArchive` 类表示一个可以容纳多个文件的 TAR 容器。`CreateEntry` 方法向存档添加文件条目。库在内部构建 TAR 结构并应用 LZMA 压缩，仅用几行代码即可生成单个 `*.tar.lz` 文件。此方式在 Windows、Linux 和 macOS 上均能一致工作，无需任何本地依赖。

## 什么是 tar.lz 压缩？

`tar.lz` 是使用 LZMA 算法（通常简称为 **LZ**）压缩的 TAR 存档。它将 TAR 的文件分组简易性与 LZ 的高压缩比相结合，非常适用于备份文件、软件包分发或任何对带宽有要求的场景。

## 为什么使用 Aspose.Zip for .NET？

Aspose.Zip 提供纯托管、跨平台的解决方案，可在无需外部工具的情况下创建 TAR、ZIP 和基于 LZ 的存档，支持 **35+ 种存档格式**，并在大文件上实现高达 **30 % 更佳的压缩率**。该库还提供详细的异常信息以实现健壮的错误处理，能够平滑集成到 .NET 日志框架，并为长时间运行的操作提供进度事件。

## 前置条件
- **Aspose.Zip for .NET** 库 – 从 [Aspose.Zip .NET 下载页面](https://releases.aspose.com/zip/net/) 下载。  
- 包含待归档文件的文件夹。该文件夹的路径将存储在 `dataDir` 变量中（您将在步骤 3 中设置）。

## 导入命名空间

添加所需的命名空间，以便编译器知道我们将使用的类所在位置。

```csharp
using System;
using Aspose.Zip.Tar;
```

## 如何创建 tar.lz 存档 – 步骤指南

### 步骤 1：压缩单个文件

`TarArchive` 类是 Aspose.Zip 的顶层对象，表示内存中的单个 TAR 文件。

**说明**

- `new TarArchive()` 创建一个空的 TAR 容器。  
- `CreateEntry` 将您 `dataDir` 中的文件 `alice29.txt` 添加进去。  
- `SaveLzipped` 将存档写入磁盘并应用 LZ 压缩，生成 `archive.tar.lz`。

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 步骤 2：在单个存档中压缩多个文件

`CreateEntry` 向存档添加新的文件条目。您可以重复调用它，以捆绑任意数量的文件。

**说明**

- 代码遵循与步骤 1 相同的模式，但添加了第二个条目 (`lcet10.txt`)。  
- 您可以根据需要多次调用 `CreateEntry`；库会自动维护内部的 TAR 结构。

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 步骤 3：指定文档目录

将 `dataDir` 设置为完整的文件夹路径，例如 `@"C:\MyFiles\"`。将目录保存在变量中可以使代码更易复用和维护。

```csharp
string dataDir = "Your Document Directory";
```

## 如何使用 Aspose.Zip for .NET 压缩 tar.lz 文件？

实例化一个 `TarArchive`，使用 `CreateEntry` 添加所有源文件，然后调用 `SaveLzipped`。API 负责流缓冲和 LZMA 压缩，因此您可以获得紧凑的 `*.tar.lz` 文件，而无需将中间文件写入磁盘。

## 如何使用 Aspose.Zip for .NET 创建 tar.lz 存档？

创建一个 `TarArchive` 对象，通过 `CreateEntry` 将所需文件写入其中，最后调用 `SaveLzipped`。该方法直接将压缩后的存档写入目标位置，支持最高 **2 GB** 的存档而无需将全部内容加载到内存中。

## 常见问题与故障排除

| 症状 | 可能原因 | 解决方案 |
|---------|--------------|-----|
| 运行示例时出现 `FileNotFoundException` | `dataDir` 指向不存在的文件夹或文件名拼写错误 | 验证路径和文件名；为安全起见使用 `Path.Combine`。 |
| 输出文件为 **0 KB** | 在添加任何条目之前调用了 `archive.SaveLzipped` | 确保在调用 `SaveLzipped` 之前至少有一次 `CreateEntry`。 |
| 压缩速度似乎很慢 | 大文件使用默认缓冲区大小 | 如性能关键，可考虑分块处理文件或使用异步 I/O。 |

## 常见问题

**Q:** 我可以使用 Aspose.Zip for .NET 压缩任意大小的文件吗？  
A: 可以，库能够处理小文件和非常大的文件；它可以在不将整个存档加载到内存的情况下处理最高 **2 GB** 的存档。

**Q:** 代码是否兼容最新的 Aspose.Zip 版本？  
A: 示例针对当前版本；请始终保持 NuGet 包为最新，以获取错误修复和新功能。

**Q:** 是否有许可方面的考虑？  
A: 生产环境需要商业许可证。请参阅 [Aspose 网站](https://purchase.aspose.com/buy) 上的许可详情。

**Q:** 我可以在商业项目中使用吗？  
A: 当然——只要拥有有效许可证，即可将该库嵌入任何商业应用。

**Q:** 如果遇到问题，我可以在哪里获得帮助？  
A: 访问 [Aspose.Zip 论坛](https://forum.aspose.com/c/zip/37) 获取社区支持和官方帮助。

---

**最后更新:** 2026-12-14  
**测试环境:** Aspose.Zip for .NET (latest release)  
**作者:** Aspose  

---

## 相关教程

- [使用 Aspose.Zip for .NET 创建 tar 存档并添加文件](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [如何使用 Aspose.Zip for .NET 压缩 tar 并创建 TarBz2](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [使用 Aspose.Zip 添加文件到 tar 并创建 tarxz 存档](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}