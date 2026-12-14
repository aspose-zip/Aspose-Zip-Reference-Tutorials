---
date: 2026-12-14
description: Pelajari cara menambahkan file ke arsip tar dan membuat file tar.lz menggunakan
  Aspose.Zip for .NET API, mencakup skenario single‑file dan multi‑file dengan contoh
  yang jelas.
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
linktitle: Mengompres ke TarLz
og_description: Pelajari cara menambahkan file ke arsip tar dan menghasilkan arsip
  tar.lz menggunakan Aspose.Zip for .NET. Panduan ini menampilkan contoh single‑file
  dan multi‑file, prerequisites, serta troubleshooting tips.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Menambahkan file ke arsip tar dengan Aspose.Zip for .NET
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
title: Menambahkan file ke arsip tar dengan Aspose.Zip for .NET
url: /id/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Tambahkan file ke arsip tar dengan Aspose.Zip untuk .NET

Dalam pengembangan .NET modern, Anda sering perlu **menambahkan file ke arsip tar** dan mengompresnya untuk mengurangi ukuran penyebaran dan waktu transfer jaringan. Baik Anda sedang menyiapkan cadangan, menggabungkan sumber daya untuk unggahan cloud, atau membuat paket distribusi, arsip tar.lz memberikan yang terbaik dari kedua dunia: pengelompokan file yang sederhana plus kompresi LZ dengan rasio tinggi. Tutorial ini memandu Anda melalui implementasi bersih dan siap produksi menggunakan Aspose.Zip untuk .NET.

## Jawaban Cepat
- **Library apa yang harus saya gunakan?** Aspose.Zip for .NET.  
- **Berapa lama implementasinya?** Sekitar 5‑10 menit untuk contoh dasar.  
- **Apakah saya memerlukan lisensi?** Versi percobaan gratis dapat digunakan untuk pengujian; lisensi komersial diperlukan untuk produksi.  
- **Versi .NET apa yang didukung?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Bisakah saya mengompres beberapa file sekaligus?** Ya – cukup tambahkan lebih banyak entri sebelum menyimpan.

## Cara menambahkan file ke arsip tar menggunakan Aspose.Zip untuk .NET?

Muatan file sumber Anda, buat instance `TarArchive`, tambahkan setiap file dengan `CreateEntry`, dan selesaikan dengan memanggil `SaveLzipped`. Kelas `TarArchive` mewakili sebuah kontainer TAR yang dapat menampung banyak file. Metode `CreateEntry` menambahkan entri file ke arsip. Perpustakaan membangun struktur TAR dan menerapkan kompresi LZMA secara internal, menghasilkan satu file `*.tar.lz` hanya dalam beberapa baris kode. Ini berfungsi secara konsisten di Windows, Linux, dan macOS tanpa ketergantungan native apa pun.

## Apa itu kompresi tar.lz?

`tar.lz` adalah arsip TAR yang telah dikompresi menggunakan algoritma LZMA (sering disebut hanya **LZ**). Ini menggabungkan kesederhanaan pengelompokan file TAR dengan rasio kompresi tinggi LZ, menjadikannya ideal untuk file cadangan, distribusi paket, atau skenario apa pun di mana bandwidth penting.

## Mengapa menggunakan Aspose.Zip untuk .NET?

Aspose.Zip menyediakan solusi pure‑managed, lintas‑platform yang membuat arsip TAR, ZIP, dan berbasis LZ tanpa alat eksternal, mendukung **35+ format arsip**, dan memberikan hingga **30 % kompresi lebih baik** pada file besar. Perpustakaan juga menawarkan pengecualian terperinci untuk penanganan error yang kuat, terintegrasi mulus dengan kerangka kerja logging .NET, dan menyediakan event progres untuk operasi yang berjalan lama.

## Prasyarat
- **Aspose.Zip for .NET** library – unduh dari [halaman unduhan Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Sebuah folder yang berisi file yang ingin Anda arsipkan. Path ke folder ini akan disimpan dalam variabel `dataDir` (Anda akan mengaturnya pada Langkah 3).

## Impor namespace
Tambahkan namespace yang diperlukan agar kompiler mengetahui di mana menemukan kelas yang akan kita gunakan.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Cara membuat arsip tar.lz – panduan langkah‑demi‑langkah

### Langkah 1: kompres satu file
Kelas `TarArchive` adalah objek tingkat atas Aspose.Zip yang mewakili satu file TAR dalam memori.  

**Penjelasan**

- `new TarArchive()` membuat kontainer TAR kosong.  
- `CreateEntry` menambahkan file `alice29.txt` dari `dataDir` Anda.  
- `SaveLzipped` menulis arsip ke disk dan menerapkan kompresi LZ, menghasilkan `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Langkah 2: kompres beberapa file dalam satu arsip
`CreateEntry` menambahkan entri file baru ke arsip. Anda dapat memanggilnya berulang kali untuk menggabungkan sebanyak mungkin file yang diperlukan.  

**Penjelasan**

- Kode mengikuti pola yang sama seperti Langkah 1, tetapi menambahkan entri kedua (`lcet10.txt`).  
- Anda dapat mengulang `CreateEntry` sebanyak yang diperlukan; perpustakaan secara otomatis memelihara struktur TAR internal.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Langkah 3: tentukan direktori dokumen Anda
Setel `dataDir` ke path folder yang lengkap, misalnya `@"C:\MyFiles\"`. Menyimpan direktori dalam variabel membuat kode dapat digunakan kembali dan lebih mudah dipelihara.

```csharp
string dataDir = "Your Document Directory";
```

## Cara mengompres file tar.lz dengan Aspose.Zip untuk .NET?

Instansiasi `TarArchive`, tambahkan setiap file sumber dengan `CreateEntry`, lalu panggil `SaveLzipped`. API menangani buffering stream dan kompresi LZMA, sehingga Anda mendapatkan file `*.tar.lz` yang kompak tanpa menulis file perantara ke disk.

## Cara membuat arsip tar.lz menggunakan Aspose.Zip untuk .NET?

Buat objek `TarArchive`, beri file yang diinginkan melalui `CreateEntry`, dan akhirnya panggil `SaveLzipped`. Metode ini menulis arsip terkompres langsung ke lokasi target, mendukung arsip hingga **2 GB** tanpa memuat seluruh konten ke memori.

## Kesalahan umum & pemecahan masalah
| Gejala | Penyebab kemungkinan | Perbaikan |
|---------|--------------|-----|
| `FileNotFoundException` saat menjalankan contoh | `dataDir` mengarah ke folder yang tidak ada atau nama file salah ketik | Verifikasi path dan nama file; gunakan `Path.Combine` untuk keamanan. |
| File output berukuran **0 KB** | `archive.SaveLzipped` dipanggil sebelum ada entri yang ditambahkan | Pastikan setidaknya satu pemanggilan `CreateEntry` sebelum `SaveLzipped`. |
| Kompresi terasa lambat | File besar dengan ukuran buffer default | Pertimbangkan memproses file dalam potongan atau menggunakan I/O asynchronous jika kinerja penting. |

## Pertanyaan yang sering diajukan

**Q:** Bisakah saya mengompres file dengan ukuran apa pun menggunakan Aspose.Zip untuk .NET?  
A: Ya, perpustakaan menangani baik file kecil maupun sangat besar; dapat memproses arsip hingga **2 GB** tanpa memuat seluruh arsip ke memori.

**Q:** Apakah kode ini kompatibel dengan rilis terbaru Aspose.Zip?  
A: Contoh ini menargetkan versi saat ini; selalu perbarui paket NuGet untuk perbaikan bug dan fitur baru.

**Q:** Apakah ada pertimbangan lisensi?  
A: Lisensi komersial diperlukan untuk penggunaan produksi. Lihat detail lisensi di [situs Aspose](https://purchase.aspose.com/buy).

**Q:** Bisakah saya menggunakan ini dalam proyek komersial?  
A: Tentu – setelah Anda memiliki lisensi yang valid, Anda dapat menyematkan perpustakaan ini dalam aplikasi komersial apa pun.

**Q:** Di mana saya dapat mendapatkan bantuan jika mengalami masalah?  
A: Kunjungi [forum Aspose.Zip](https://forum.aspose.com/c/zip/37) untuk dukungan komunitas dan bantuan resmi.

**Terakhir Diperbarui:** 2026-12-14  
**Diuji Dengan:** Aspose.Zip for .NET (latest release)  
**Penulis:** Aspose  

## Tutorial terkait

- [Buat arsip tar dan tambahkan file ke tar dengan Aspose.Zip untuk .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Cara mengompres tar dan membuat TarBz2 dengan Aspose.Zip untuk .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Tambahkan file ke tar dan buat arsip tarxz dengan Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}