---
date: 2026-12-14
description: Aspose.Zip for .NET API'sini kullanarak bir tar arşivine dosya eklemeyi
  ve bir tar.lz dosyası oluşturmayı öğrenin; tek dosyalı ve çok dosyalı senaryoları
  net örneklerle kapsar.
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
linktitle: TarLz'ye Sıkıştırma
og_description: Aspose.Zip for .NET kullanarak bir tar arşivine dosya eklemeyi ve
  bir tar.lz arşivi oluşturmayı öğrenin. Kılavuz, tek dosyalı ve çok dosyalı örnekleri,
  ön koşulları ve sorun giderme ipuçlarını gösterir.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Aspose.Zip for .NET ile tar arşivine dosya ekleme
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
title: Aspose.Zip for .NET ile tar arşivine dosya ekleme
url: /tr/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Zip for .NET ile tar arşivine dosya ekleme

Modern .NET geliştirmesinde, genellikle **tar arşivine dosya eklemeniz** ve dağıtım boyutunu ve ağ aktarım sürelerini azaltmak için sıkıştırmanız gerekir. Yedek hazırlıyor, bulut yüklemesi için kaynakları paketliyor ya da bir dağıtım paketi oluşturuyor olsanız, bir tar.lz arşivi size iki dünyanın en iyisini sunar: basit dosya gruplama ve yüksek oranlı LZ sıkıştırması. Bu öğretici, Aspose.Zip for .NET kullanarak temiz, üretime hazır bir uygulamayı adım adım gösterir.

## Hızlı cevaplar
- **Hangi kütüphane kullanılmalı?** Aspose.Zip for .NET.  
- **Uygulama ne kadar sürer?** Temel bir örnek için yaklaşık 5‑10 dakika.  
- **Lisans gerekli mi?** Test için ücretsiz deneme çalışır; üretim için ticari lisans gereklidir.  
- **Hangi .NET sürümleri destekleniyor?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Birden fazla dosyayı aynı anda sıkıştırabilir miyim?** Evet – kaydetmeden önce daha fazla giriş ekleyin.

## Aspose.Zip for .NET kullanarak tar arşivine dosya nasıl eklenir?

Kaynak dosyalarınızı yükleyin, bir `TarArchive` örneği oluşturun, her dosyayı `CreateEntry` ile ekleyin ve `SaveLzipped` metodunu çağırarak işlemi tamamlayın. `TarArchive` sınıfı, birden fazla dosya tutabilen bir TAR konteynerini temsil eder. `CreateEntry` yöntemi arşive bir dosya girişi ekler. Kütüphane, TAR yapısını oluşturur ve dahili olarak LZMA sıkıştırmasını uygular, sadece birkaç satır kodla tek bir `*.tar.lz` dosyası üretir. Bu, Windows, Linux ve macOS üzerinde herhangi bir yerel bağımlılık olmadan tutarlı şekilde çalışır.

## tar.lz sıkıştırması nedir?

`tar.lz`, LZMA algoritması (genellikle sadece **LZ** olarak adlandırılır) kullanılarak sıkıştırılmış bir TAR arşividir. TAR’ın dosya gruplama basitliğini LZ’nin yüksek sıkıştırma oranı ile birleştirir; bu da yedek dosyaları, paket dağıtımı veya bant genişliğinin önemli olduğu her senaryo için idealdir.

## Neden Aspose.Zip for .NET kullanılmalı?

Aspose.Zip, harici araçlar olmadan TAR, ZIP ve LZ tabanlı arşivler oluşturan saf‑yönetilen, çapraz‑platform bir çözüm sunar, **35+ arşiv formatını** destekler ve büyük dosyalarda **%30’a kadar daha iyi sıkıştırma** sağlar. Kütüphane ayrıca sağlam hata yönetimi için ayrıntılı istisnalar sunar, .NET günlükleme çerçeveleriyle sorunsuz entegrasyon sağlar ve uzun süren işlemler için ilerleme olayları sağlar.

## Önkoşullar
- **Aspose.Zip for .NET** kütüphanesi – [Aspose.Zip .NET indirme sayfasından](https://releases.aspose.com/zip/net/) indirin.  
- Arşivlemek istediğiniz dosyaları içeren bir klasör. Bu klasörün yolu `dataDir` değişkeninde saklanacaktır (Adım 3'te ayarlayacaksınız).

## Ad alanlarını içe aktar
Gereken ad alanlarını ekleyin, böylece derleyici kullanacağımız sınıfların nerede olduğunu bilir.

```csharp
using System;
using Aspose.Zip.Tar;
```

## tar.lz arşivi oluşturma – adım adım rehber

### Adım 1: tek bir dosyayı sıkıştırma
`TarArchive` sınıfı, Aspose.Zip'in bellek içinde tek bir TAR dosyasını temsil eden üst‑seviye nesnesidir.  

**Explanation**

- `new TarArchive()` boş bir TAR konteyneri oluşturur.  
- `CreateEntry` `dataDir` içindeki `alice29.txt` dosyasını ekler.  
- `SaveLzipped` arşivi diske yazar ve LZ sıkıştırması uygular, `archive.tar.lz` oluşturur.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Adım 2: tek bir arşivde birden fazla dosyayı sıkıştırma
`CreateEntry` arşive yeni bir dosya girişi ekler. İhtiyacınız kadar dosyayı paketlemek için bunu tekrarlayarak çağırabilirsiniz.  

**Explanation**

- Kod, Adım 1 ile aynı deseni izler, ancak ikinci bir giriş (`lcet10.txt`) ekler.  
- `CreateEntry`'i gerektiği kadar tekrarlayabilirsiniz; kütüphane otomatik olarak iç TAR yapısını korur.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Adım 3: belge dizininizi belirtin
`dataDir` değişkenini tam nitelikli bir klasör yolu olarak ayarlayın, örneğin `@"C:\MyFiles\"`. Dizini bir değişkende tutmak kodun yeniden kullanılabilirliğini ve bakımını kolaylaştırır.

```csharp
string dataDir = "Your Document Directory";
```

## Aspose.Zip for .NET ile tar.lz dosyalarını nasıl sıkıştırılır?

Bir `TarArchive` örneği oluşturun, her kaynak dosyayı `CreateEntry` ile ekleyin ve ardından `SaveLzipped` metodunu çağırın. API, akış tamponlamasını ve LZMA sıkıştırmasını yönetir, böylece ara dosyaları diske yazmadan kompakt bir `*.tar.lz` dosyası elde edersiniz.

## Aspose.Zip for .NET kullanarak tar.lz arşivi nasıl oluşturulur?

`TarArchive` nesnesi oluşturun, istenen dosyaları `CreateEntry` ile besleyin ve sonunda `SaveLzipped` metodunu çağırın. Bu yöntem sıkıştırılmış arşivi doğrudan hedef konuma yazar, tüm içeriği belleğe yüklemeden **2 GB**'a kadar arşivleri destekler.

## Yaygın tuzaklar ve sorun giderme
| Belirti | Muhtemel neden | Çözüm |
|---------|----------------|------|
| `FileNotFoundException` örnek çalıştırılırken | `dataDir` var olmayan bir klasöre işaret ediyor veya dosya adı hatalı yazılmış | Yolu ve dosya adlarını doğrulayın; güvenlik için `Path.Combine` kullanın. |
| Çıktı dosyası **0 KB** | `archive.SaveLzipped` herhangi bir giriş eklenmeden önce çağrıldı | `SaveLzipped`'den önce en az bir `CreateEntry` çağrısı yapıldığından emin olun. |
| Sıkıştırma yavaş görünüyor | Varsayılan tampon boyutuyla büyük dosyalar | Performans kritikse dosyaları parçalar halinde işleme veya asenkron I/O kullanmayı düşünün. |

## Sıkça Sorulan Sorular

**S:** Aspose.Zip for .NET ile herhangi bir boyutta dosya sıkıştırabilir miyim?  
**C:** Evet, kütüphane hem küçük hem de çok büyük dosyaları yönetir; tüm arşivi belleğe yüklemeden **2 GB**'a kadar arşivleri işleyebilir.

**S:** Kod, en son Aspose.Zip sürümüyle uyumlu mu?  
**C:** Örnek mevcut sürümü hedefler; hata düzeltmeleri ve yeni özellikler için NuGet paketini her zaman güncel tutun.

**S:** Lisans konuları var mı?  
**C:** Üretim kullanımı için ticari lisans gereklidir. Lisans detayları için [Aspose web sitesine](https://purchase.aspose.com/buy) bakın.

**S:** Bunu ticari bir projede kullanabilir miyim?  
**C:** Kesinlikle – geçerli bir lisansınız olduğunda, kütüphaneyi herhangi bir ticari uygulamaya entegre edebilirsiniz.

**S:** Sorun yaşarsam nereden yardım alabilirim?  
**C:** Topluluk desteği ve resmi yardım için [Aspose.Zip forumunu](https://forum.aspose.com/c/zip/37) ziyaret edin.

**Son Güncelleme:** 2026-12-14  
**Test Edilen:** Aspose.Zip for .NET (en son sürüm)  
**Yazar:** Aspose  

---

## İlgili öğreticiler

- [Aspose.Zip for .NET ile tar arşivi oluşturma ve tar'a dosya ekleme](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Aspose.Zip for .NET ile tar sıkıştırma ve TarBz2 oluşturma](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Aspose.Zip ile tar'a dosya ekleme ve tarxz arşivi oluşturma](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}