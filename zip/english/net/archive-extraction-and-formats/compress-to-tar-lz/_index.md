---
date: 2026-12-14
description: Learn how to add files to a tar archive and create a tar.lz file using
  the Aspose.Zip for .NET API, covering single‑file and multi‑file scenarios with
  clear examples.
images:
- /net/archive-extraction-and-formats/compress-to-tar-lz/og-image.png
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
linktitle: Compressing to TarLz
og_description: Learn how to add files to a tar archive and generate a tar.lz archive
  using Aspose.Zip for .NET. The guide shows single‑file and multi‑file examples,
  prerequisites, and troubleshooting tips.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Add files to tar archive with Aspose.Zip for .NET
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
title: Add files to tar archive with Aspose.Zip for .NET
url: /net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Add files to tar archive with Aspose.Zip for .NET

In modern .NET development, you often need to **add files to a tar archive** and compress it to reduce deployment size and network transfer times. Whether you are preparing a backup, bundling resources for a cloud upload, or creating a distribution package, a tar.lz archive gives you the best of both worlds: simple file grouping plus high‑ratio LZ compression. This tutorial walks you through a clean, production‑ready implementation using Aspose.Zip for .NET.

## Quick answers
- **What library should I use?** Aspose.Zip for .NET.  
- **How long does the implementation take?** About 5‑10 minutes for a basic example.  
- **Do I need a license?** A free trial works for testing; a commercial license is required for production.  
- **Which .NET versions are supported?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Can I compress multiple files at once?** Yes – just add more entries before saving.

## How to add files to tar archive using Aspose.Zip for .NET?

Load your source files, create a `TarArchive` instance, add each file with `CreateEntry`, and finish by calling `SaveLzipped`. The `TarArchive` class represents a TAR container that can hold multiple files. The `CreateEntry` method adds a file entry to the archive. The library builds the TAR structure and applies LZMA compression internally, delivering a single `*.tar.lz` file in just a few lines of code. This works consistently on Windows, Linux, and macOS without any native dependencies.

## What is tar.lz compression?

`tar.lz` is a TAR archive that has been compressed using the LZMA algorithm (often referred to simply as **LZ**). It combines the simplicity of TAR’s file‑grouping with the high compression ratio of LZ, making it ideal for backup files, package distribution, or any scenario where bandwidth matters.

## Why use Aspose.Zip for .NET?

Aspose.Zip provides a pure‑managed, cross‑platform solution that creates TAR, ZIP, and LZ‑based archives without external tools, supports **35+ archive formats**, and delivers up to **30 % better compression** on large files. The library also offers detailed exceptions for robust error handling, integrates smoothly with .NET logging frameworks, and supplies progress events for long‑running operations.

## Prerequisites
- **Aspose.Zip for .NET** library – download it from the [Aspose.Zip .NET download page](https://releases.aspose.com/zip/net/).  
- A folder that contains the files you want to archive. The path to this folder will be stored in the `dataDir` variable (you’ll set it in Step 3).

## Import namespaces
Add the required namespaces so the compiler knows where to find the classes we’ll use.

```csharp
using System;
using Aspose.Zip.Tar;
```

## How to create tar.lz archive – step‑by‑step guide

### Step 1: compress a single file
The `TarArchive` class is Aspose.Zip's top‑level object that represents a single TAR file in memory.  

**Explanation**

- `new TarArchive()` creates an empty TAR container.  
- `CreateEntry` adds the file `alice29.txt` from your `dataDir`.  
- `SaveLzipped` writes the archive to disk and applies LZ compression, producing `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Step 2: compress multiple files in one archive
`CreateEntry` adds a new file entry to the archive. You can call it repeatedly to bundle as many files as needed.  

**Explanation**

- The code follows the same pattern as Step 1, but adds a second entry (`lcet10.txt`).  
- You can repeat `CreateEntry` as many times as required; the library automatically maintains the internal TAR structure.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Step 3: specify your document directory
Set `dataDir` to a fully‑qualified folder path, e.g., `@"C:\MyFiles\"`. Keeping the directory in a variable makes the code reusable and easier to maintain.

```csharp
string dataDir = "Your Document Directory";
```

## How to compress tar.lz files with Aspose.Zip for .NET?

Instantiate a `TarArchive`, add every source file with `CreateEntry`, then call `SaveLzipped`. The API handles stream buffering and LZMA compression, so you get a compact `*.tar.lz` file without writing intermediate files to disk.

## How to create tar.lz archive using Aspose.Zip for .NET?

Create a `TarArchive` object, feed it with the desired files via `CreateEntry`, and finally invoke `SaveLzipped`. The method writes the compressed archive directly to the target location, supporting archives up to **2 GB** without loading the entire content into memory.

## Common pitfalls & troubleshooting
| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `FileNotFoundException` when running the sample | `dataDir` points to a non‑existent folder or the file name is misspelled | Verify the path and file names; use `Path.Combine` for safety. |
| Output file is **0 KB** | `archive.SaveLzipped` was called before any entries were added | Ensure at least one `CreateEntry` call precedes `SaveLzipped`. |
| Compression seems slow | Large files with default buffer size | Consider processing files in chunks or using asynchronous I/O if performance is critical. |

## Frequently asked questions

**Q:** Can I compress files of any size using Aspose.Zip for .NET?  
A: Yes, the library handles both small and very large files; it can process archives up to **2 GB** without loading the whole archive into memory.

**Q:** Is the code compatible with the latest Aspose.Zip release?  
A: The sample targets the current version; always keep the NuGet package up to date for bug fixes and new features.

**Q:** Are there licensing considerations?  
A: A commercial license is required for production use. See the licensing details on the [Aspose website](https://purchase.aspose.com/buy).

**Q:** Can I use this in a commercial project?  
A: Absolutely – once you have a valid license, you can embed the library in any commercial application.

**Q:** Where can I get help if I run into issues?  
A: Visit the [Aspose.Zip forum](https://forum.aspose.com/c/zip/37) for community support and official assistance.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Zip for .NET (latest release)  
**Author:** Aspose  

---



## Related tutorials

- [Create tar archive and add files to tar with Aspose.Zip for .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [How to compress tar and create TarBz2 with Aspose.Zip for .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Add files to tar and create tarxz archive with Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}