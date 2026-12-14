---
date: 2026-12-14
description: Ismerje meg, hogyan adhat fájlokat egy tar archívumhoz, és hozhat létre
  tar.lz fájlt az Aspose.Zip for .NET API használatával, egy‑ és többfájlos eseteket
  bemutató egyértelmű példákkal.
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
linktitle: Tömörítés TarLz formátumba
og_description: Ismerje meg, hogyan adhat fájlokat egy tar archívumhoz, és hozhat
  létre tar.lz archívumot az Aspose.Zip for .NET használatával. A útmutató egy‑ és
  többfájlos példákat, előfeltételeket és hibaelhárítási tippeket mutat be.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Fájlok hozzáadása tar archívumhoz az Aspose.Zip for .NET segítségével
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
title: Fájlok hozzáadása tar archívumhoz az Aspose.Zip for .NET segítségével
url: /hu/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Fájlok hozzáadása tar archívumhoz az Aspose.Zip for .NET segítségével

A modern .NET fejlesztésben gyakran szükséges **fájlokat hozzáadni egy tar archívumhoz** és tömöríteni azt a telepítési méret és a hálózati átvitel idejének csökkentése érdekében. Akár biztonsági mentést készít, erőforrásokat csomagol felhőfeltöltéshez, vagy elosztási csomagot hoz létre, a tar.lz archívum a két világ legjobbját kínálja: egyszerű fájlcsoportosítás és magas tömörítési arányú LZ tömörítés. Ez az útmutató lépésről lépésre bemutat egy tiszta, termelésre kész megvalósítást az Aspose.Zip for .NET használatával.

## Gyors válaszok
- **Melyik könyvtárat használjam?** Aspose.Zip for .NET.  
- **Mennyi időt vesz igénybe a megvalósítás?** Körülbelül 5‑10 perc egy alap példához.  
- **Szükségem van licencre?** Egy ingyenes próba verzió teszteléshez működik; a termeléshez kereskedelmi licenc szükséges.  
- **Mely .NET verziók támogatottak?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Tömöríthetek több fájlt egyszerre?** Igen – csak adj hozzá több bejegyzést a mentés előtt.

## Hogyan adjunk fájlokat tar archívumhoz az Aspose.Zip for .NET használatával?

Töltsd be a forrásfájlokat, hozz létre egy `TarArchive` példányt, add hozzá minden fájlt a `CreateEntry` metódussal, majd fejezd be a `SaveLzipped` meghívásával. A `TarArchive` osztály egy TAR tárolót képvisel, amely több fájlt is tartalmazhat. A `CreateEntry` metódus egy fájlbejegyzést ad az archívumhoz. A könyvtár felépíti a TAR struktúrát és belsőleg LZMA tömörítést alkalmaz, néhány kódsorral egy `*.tar.lz` fájlt eredményezve. Ez Windows, Linux és macOS rendszereken konzisztensen működik, külső függőségek nélkül.

## Mi az a tar.lz tömörítés?

`tar.lz` egy TAR archívum, amelyet az LZMA algoritmus (gyakran egyszerűen **LZ**-nek hívják) tömörít. Ötvözi a TAR egyszerű fájlcsoportosítását a magas tömörítési arányú LZ-vel, így ideális biztonsági mentésekhez, csomagelosztáshoz vagy bármilyen olyan helyzetben, ahol a sávszélesség számít.

## Miért használjuk az Aspose.Zip for .NET-et?

Az Aspose.Zip egy tisztán kezelt, platformfüggetlen megoldást kínál, amely külső eszközök nélkül hoz létre TAR, ZIP és LZ‑alapú archívumokat, támogat **35+ archívumformátumot**, és akár **30 % jobb tömörítést** biztosít nagy fájlok esetén. A könyvtár részletes kivételeket biztosít a robusztus hibakezeléshez, zökkenőmentesen integrálódik a .NET naplózási keretrendszerekkel, és előrehaladási eseményeket kínál hosszú műveletekhez.

## Előfeltételek
- **Aspose.Zip for .NET** könyvtár – töltsd le a [Aspose.Zip .NET letöltési oldalról](https://releases.aspose.com/zip/net/).  
- Egy mappa, amely tartalmazza a archiválni kívánt fájlokat. Ennek a mappának az elérési útja a `dataDir` változóban lesz tárolva (a 3. lépésben állítod be).

## Névterek importálása
Add hozzá a szükséges névtereket, hogy a fordító tudja, hol találja a használandó osztályokat.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Hogyan hozzunk létre tar.lz archívumot – lépésről‑lépésre útmutató

### 1. lépés: egyetlen fájl tömörítése
A `TarArchive` osztály az Aspose.Zip legfelső szintű objektuma, amely egyetlen TAR fájlt képvisel a memóriában.  

**Magyarázat**

- `new TarArchive()` egy üres TAR tárolót hoz létre.  
- `CreateEntry` hozzáadja az `alice29.txt` fájlt a `dataDir`-ből.  
- `SaveLzipped` a lemezre írja az archívumot és LZ tömörítést alkalmaz, így létrejön az `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 2. lépés: több fájl tömörítése egy archívumban
`CreateEntry` új fájlbejegyzést ad az archívumhoz. Többször is meghívható, hogy a szükséges számú fájlt csomagolja.  

**Magyarázat**

- A kód ugyanazt a mintát követi, mint az 1. lépés, de egy második bejegyzést (`lcet10.txt`) ad hozzá.  
- A `CreateEntry` hívást annyiszor megismételheted, ahányra szükség van; a könyvtár automatikusan fenntartja a belső TAR struktúrát.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 3. lépés: a dokumentum könyvtárának megadása
Állítsd be a `dataDir` változót egy teljes elérési útra, például `@"C:\\MyFiles\\"`. A könyvtár változóban tartása újrahasználhatóvá és könnyebben karbantarthatóvá teszi a kódot.

```csharp
string dataDir = "Your Document Directory";
```

## Hogyan tömörítsünk tar.lz fájlokat az Aspose.Zip for .NET segítségével?

Hozz létre egy `TarArchive` példányt, add hozzá minden forrásfájlt a `CreateEntry`-vel, majd hívd meg a `SaveLzipped`-et. Az API kezeli a stream pufferelést és az LZMA tömörítést, így egy kompakt `*.tar.lz` fájlt kapsz anélkül, hogy köztes fájlokat írnál a lemezre.

## Hogyan hozzunk létre tar.lz archívumot az Aspose.Zip for .NET használatával?

Hozz létre egy `TarArchive` objektumot, add meg a kívánt fájlokat a `CreateEntry`-vel, majd végül hívd meg a `SaveLzipped`-et. A metódus a tömörített archívumot közvetlenül a célhelyre írja, és **2 GB**-ig terjedő archívumokat támogat anélkül, hogy a teljes tartalmat a memóriába töltené.

## Gyakori buktatók és hibaelhárítás
| Tünet | Valószínű ok | Javítás |
|---------|--------------|-----|
| `FileNotFoundException` a minta futtatásakor | `dataDir` egy nem létező mappára mutat, vagy a fájlnév el van gépelve | Ellenőrizd az útvonalat és a fájlneveket; biztonság kedvéért használd a `Path.Combine`-t. |
| A kimeneti fájl **0 KB** | `archive.SaveLzipped` hívásra került, mielőtt bármilyen bejegyzés hozzá lett volna adva | Győződj meg arról, hogy legalább egy `CreateEntry` hívás megelőzi a `SaveLzipped`-et. |
| A tömörítés lassúnak tűnik | Nagy fájlok az alapértelmezett puffermérettel | Fontold meg a fájlok darabokban történő feldolgozását vagy aszinkron I/O használatát, ha a teljesítmény kritikus. |

## Gyakran ismételt kérdések

**Q:** Tömöríthetek bármilyen méretű fájlokat az Aspose.Zip for .NET használatával?  
A: Igen, a könyvtár kezeli a kis és nagyon nagy fájlokat is; képes **2 GB**-ig terjedő archívumokat feldolgozni anélkül, hogy az egész archívumot a memóriába töltené.

**Q:** Kompatibilis a kód a legújabb Aspose.Zip kiadással?  
A: A minta a jelenlegi verzióra van célzva; mindig tartsd naprakészen a NuGet csomagot a hibajavítások és új funkciók érdekében.

**Q:** Vannak licencelési szempontok?  
A: Kereskedelmi licenc szükséges a termeléshez. Lásd a licenc részleteit az [Aspose weboldalán](https://purchase.aspose.com/buy).

**Q:** Használhatom ezt kereskedelmi projektben?  
A: Természetesen – amint érvényes licencet szereztél, a könyvtárat bármely kereskedelmi alkalmazásba beágyazhatod.

**Q:** Hol kaphatok segítséget, ha problémám adódik?  
A: Látogasd meg az [Aspose.Zip fórumot](https://forum.aspose.com/c/zip/37) a közösségi támogatás és a hivatalos segítség érdekében.

---

**Utolsó frissítés:** 2026-12-14  
**Tesztelve:** Aspose.Zip for .NET (legújabb kiadás)  
**Szerző:** Aspose  

---

## Kapcsolódó oktatóanyagok

- [Tar archívum létrehozása és fájlok hozzáadása tar-hoz az Aspose.Zip for .NET használatával](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Hogyan tömörítsünk tar-t és hozzunk létre TarBz2-t az Aspose.Zip for .NET használatával](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Fájlok hozzáadása tar-hoz és tarxz archívum létrehozása az Aspose.Zip használatával](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}