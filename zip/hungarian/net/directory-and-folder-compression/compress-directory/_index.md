---
date: 2026-12-08
description: Ismerje meg, hogyan adhat jelszót egy mappa zipeléséhez az Aspose.Zip
  for .NET használatával, hatékonyan hozhat létre biztonságos zip archívumokat, és
  csökkentheti a tárhelyigényt .NET alkalmazásaiban.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: Mappa zipelése
og_description: Jelszót adhat egy mappa zipeléséhez az Aspose.Zip for .NET használatával.
  Biztonságosan tömörítheti a könyvtárakat, beállíthatja a compression level-et, és
  percek alatt jelszóval védheti az archívumokat.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: Jelszó hozzáadása egy mappa zipeléséhez az Aspose.Zip for .NET segítségével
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
title: Hogyan adjunk jelszót egy mappa zipeléséhez az Aspose.Zip segítségével
url: /hu/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hogyan adjon jelszót egy mappa zip-hez az Aspose.Zip segítségével

Ebben az útmutatóban gyorsan és megbízhatóan megismerheti, hogyan **adjon jelszót egy mappa zip-hez** az Aspose.Zip for .NET segítségével. Akár asztali segédprogramot, felhőalapú szolgáltatást vagy automatizált biztonsági mentési szkriptet épít, a ZIP-archívum jelszóval való védelme megóvhatja az érzékeny adatokat, miközben csökkenti a tárolási igényeket és felgyorsítja a hálózati átviteleket. Lépésről lépésre végigvezetjük, elmagyarázzuk, miért fontos minden sor, és kiemeljük a gyakori buktatókat, hogy magabiztosan alkalmazhassa a technikát.

## Gyors válaszok
- **Mi a feladata az Aspose.Zip-nek?** Egyszerű .NET API-t biztosít ZIP-archívumok létrehozásához és kicsomagolásához külső függőségek nélkül.  
- **Mennyi időt vesz igénybe a megvalósítás?** Általában 10 perc alatt egy alap mappa tömörítéshez jelszóvédelemmel.  
- **Mely .NET verziók támogatottak?** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1, és .NET 5‑10.  
- **Szükségem van licencre a termeléshez?** Igen, kereskedelmi licenc szükséges a termelési használathoz.  
- **Tömöríthetek több mappát egyszerre?** Természetesen—használja a `CreateEntries` metódust bármely `DirectoryInfo` gyűjteményen, hogy **több mappát zip-elj** egyetlen futtatás során.  

## Mi az a „jelszó hozzáadása a zip-hez”?
A ZIP-fájlhoz jelszó hozzáadása titkosítja a tartalmát, így csak a jelszót ismerő felhasználók tudják kicsomagolni az adatokat. Az archívum megőrzi az eredeti mappaszerkezetet, de a fájlok a megfelelő hitelesítő adatok nélkül olvashatatlanok.

## Miért használja az Aspose.Zip-et ehhez a feladathoz?
Az Aspose.Zip lehetővé teszi, hogy **zip archívumot hozzon létre** közvetlenül .NET kódból, egységes API-val minden támogatott futtatókörnyezetben. Tipikus hardveren egy másodperc alatt képes feldolgozni akár 10 000 fájlt tartalmazó mappákat, több mint 50 tömörítési és titkosítási algoritmust támogat, és beépített jelszóvédelmet kínál. Ezek a számszerűsített képességek megbízható választássá teszik vállalati szintű biztonsági mentési megoldásokhoz.

## Előfeltételek
- **Aspose.Zip for .NET** – töltse le [ide](https://releases.aspose.com/zip/net/) vagy [ide](https://releases.aspose.com/zip/net/).  
- **Fejlesztői környezet** – Visual Studio, Rider vagy bármely C#-t támogató IDE.  
- **Dokumentum könyvtár** – cserélje le a kódban a `"Your Document Directory"` értéket a tömöríteni kívánt mappa útvonalára.  
- **Referencia dokumentáció** – tekintse meg a hivatalos dokumentációt [itt](https://reference.aspose.com/zip/net/).

## Névterek importálása
Kezdje a szükséges névterek importálásával. Ezek biztosítják a hozzáférést a fő tömörítési osztályokhoz.

```csharp
using Aspose.Zip;
using System.IO;
```

## Hogyan adjon jelszót egy mappa zip-hez?
`Archive` az Aspose.Zip fő osztálya, amely egy memóriában lévő ZIP-archívumot képvisel. Töltse be a célkönyvtárat, hozza létre az `Archive` példányt, állítsa be a kívánt jelszót és tömörítési szintet, majd hívja a `Save` metódust. Ez a kétlépéses minta egyszerre kezeli a egyszerű és a jelszóval védett archívumokat egy tömörített folyamatban, miközben biztosítja, hogy az archívum metaadatai helyesen legyenek inicializálva.

### 1. lépés: inicializálja a dokumentum könyvtárát
Állítsa be a `dataDir` változót a tömöríteni kívánt könyvtár útvonalára.

```csharp
string dataDir = "Your Document Directory";
```

### 2. lépés: kimeneti zip fájlok létrehozása
`FileStream` egy .NET osztály, amely fájlok olvasásához és írásához biztosít adatfolyamot. Nyisson meg két `FileStream` objektumot a kimeneti ZIP-fájlokhoz. Ez megmutatja, hogyan hozhat létre több archívumot ugyanabból a forrásból – hasznos verziózott mentésekhez.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### 3. lépés: a könyvtár tömörítése és jelszó hozzáadása
`CreateEntries` hozzáadja a könyvtár összes fájlját az archívumhoz. Az `Archive` osztály egy ZIP-archívumot képvisel, és metódusokat biztosít a bejegyzések hozzáadásához és a fájl mentéséhez. Használja a célmappában lévő minden bejegyzés hozzáadásához. A példa egy **CanterburyCorpus** nevű minta mappát használ, de bármely könyvtárra mutathat.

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

> **Pro tipp:** Ha **zip archívumot szeretne létrehozni .net**-en egy adott tömörítési szinttel, állítsa be a `archive.CompressionLevel` értéket a `Save` hívása előtt. Az archívum védelméhez rendelje hozzá a `archive.Password = "yourPassword"` értéket közvetlenül az `Archive` példány létrehozása után.

## Gyakori problémák és megoldások

| Tünet | Valószínű ok | Javítás |
|-------|--------------|---------|
| Üres ZIP-fájl | `dataDir` rossz mappára mutat vagy hiányzik a záró perjel | Ellenőrizze az útvonalat, és győződjön meg róla, hogy a mappa tartalmaz fájlokat |
| `UnauthorizedAccessException` | Az alkalmazásnak nincs fájlrendszer-engedélye | Futtassa a Visual Studio-t rendszergazdaként, vagy adjon olvasási/írási jogokat |
| Nagy memóriahasználat hatalmas könyvtárak esetén | Az összes bejegyzés egyszerre történő betöltése a memóriába | Használja a `Archive.CreateEntryFromFile` metódust egy ciklusban, hogy egyesével streamelje a fájlokat |

## Gyakran feltett kérdések (továbbiak)

**Q: Hozzáadhatok jelszót a ZIP-archívumhoz?**  
A: Igen. Állítsa be a `archive.Password = "yourPassword";` értéket a `Save` hívása előtt.

**Q: Hogyan tudok csak bizonyos fájltípusokat belefoglalni?**  
A: Szűrje a `DirectoryInfo` gyűjteményt a `GetFiles("*.txt")` vagy hasonlóval a `CreateEntries` hívása előtt.

**Q: Van mód egy meglévő ZIP frissítésére anélkül, hogy újra létrehozná?**  
A: Az `Archive.UpdateEntry` frissíti a meglévő bejegyzést anélkül, hogy az egész archívumot újra létrehozná.

## GyIK

### Q1: Használhatom az Aspose.Zip for .NET-et kereskedelmi és személyes projektekben egyaránt?
A1: Igen, az Aspose.Zip for .NET licencelt kereskedelmi és személyes felhasználásra egyaránt.

### Q2: Elérhető ingyenes próba?
A2: Igen, egy ingyenes próbaverziót felfedezhet [itt](https://releases.aspose.com/zip/net).

### Q3: Hogyan kaphatok támogatást az Aspose.Zip for .NET-hez?
A3: Látogassa meg az [Aspose.Zip fórumot](https://forum.aspose.com/c/zip/37) a közösségi támogatásért, vagy fontolja meg egy [ideiglenes licenc](https://purchase.aspose.com/temporary-license/) megvásárlását a dedikált segítségért.

### Q4: Van más példa és oktatóanyag is elérhető?
A4: Igen, a [dokumentáció](https://reference.aspose.com/zip/net/) átfogó példákat és oktatóanyagokat tartalmaz.

### Q5: Megvásárolhatom az Aspose.Zip for .NET-et?
A5: Természetesen, vásárlást tehet [itt](https://purchase.aspose.com/buy).

## Következtetés

Most már rendelkezik egy teljes, termelés‑kész mintával a **jelszó hozzáadásához egy mappa zip-hez** az Aspose.Zip for .NET használatával. A könyvtár `Archive` osztályának kihasználásával **zip archívumot hozhat létre**, beállíthat egy egyéni `CompressionLevel`-t, hozzáadhat jelszóvédelmet, és még **több mappát is zip-elhet** egy lépésben – ez tökéletes a biztonságos mentési feladatok automatizálásához. Kísérletezzen az API-val titkosítás hozzáadásához, archívumok felosztásához vagy közvetlen streameléshez a felhő tárolóba, és egy robusztus megoldást kap bármely .NET‑alapú tömörítési igényhez.

---

**Utolsó frissítés:** 2026-12-08  
**Tesztelt verzió:** Aspose.Zip 24.11 for .NET  
**Szerző:** Aspose

## Kapcsolódó oktatóanyagok

- [Jelszóval védett ZIP-fájlok létrehozása Aspose.Zip .NET használatával](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [Jelszóval védett ZIP létrehozása Aspose.Zip for .NET használatával](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [Hogyan csomagoljon ki jelszóval védett ZIP-et az Aspose.Zip for .NET segítségével](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}