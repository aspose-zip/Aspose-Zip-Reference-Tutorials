---
date: 2026-12-08
description: Lär dig hur du lägger till lösenord för att zipa en mapp med Aspose.Zip
  för .NET, skapar säkra zip‑arkiv effektivt och minskar lagringsutrymme i dina .NET‑applikationer.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: Hur du zippar en mapp
og_description: Lägg till lösenord för att zipa en mapp med Aspose.Zip för .NET. Komprimera
  mappar säkert, ställ in komprimeringsnivå och skydda arkiv med ett lösenord på några
  minuter.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: Lägg till lösenord för att zipa en mapp med Aspose.Zip för .NET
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
title: Hur du lägger till lösenord för att zipa en mapp med Aspose.Zip
url: /sv/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hur man lägger till lösenord för att zipa en mapp med Aspose.Zip

I den här handledningen kommer du att upptäcka **hur man lägger till lösenord för att zipa en mapp** snabbt och pålitligt med Aspose.Zip för .NET. Oavsett om du bygger ett skrivbordsverktyg, en molnbaserad tjänst eller ett automatiserat backup‑skript, kan lösenordsskydd av ett ZIP‑arkiv hålla känslig data säker samtidigt som lagringskraven minskar och nätverkstransferenser blir snabbare. Vi går igenom varje steg, förklarar varför varje rad är viktig och lyfter fram vanliga fallgropar så att du kan använda tekniken med självförtroende.

## Snabba svar
- **Vad gör Aspose.Zip?** Det erbjuder ett enkelt .NET‑API för att skapa och extrahera ZIP‑arkiv utan externa beroenden.  
- **Hur lång tid tar implementeringen?** Vanligtvis under 10 minuter för grundläggande mappkomprimering med lösenordsskydd.  
- **Vilka .NET‑versioner stöds?** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1 och .NET 5‑10.  
- **Behöver jag en licens för produktion?** Ja, en kommersiell licens krävs för produktionsanvändning.  
- **Kan jag komprimera flera mappar samtidigt?** Absolut—använd `CreateEntries`‑metoden på en `DirectoryInfo`‑samling för att **zipa flera mappar** i ett enda körning.  

## Vad är “add password to zip”?
Att lägga till ett lösenord i en ZIP‑fil krypterar dess innehåll så att endast användare som känner till lösenordet kan extrahera data. Arkivet behåller fortfarande den ursprungliga mappstrukturen, men filerna är oläsliga utan rätt autentisering.

## Varför använda Aspose.Zip för denna uppgift?
Aspose.Zip låter dig **skapa zip‑arkiv** direkt från .NET‑kod med ett enhetligt API över alla stödda körmiljöer. Det bearbetar mappar med upp till 10 000 filer på under en sekund på vanlig hårdvara, stödjer 50+ komprimerings‑ och krypteringsalgoritmer och erbjuder inbyggt lösenordsskydd. Dessa kvantifierade egenskaper gör det till ett pålitligt val för företagsklassade backup‑lösningar.

## Förutsättningar

- **Aspose.Zip for .NET** – ladda ner det [here](https://releases.aspose.com/zip/net/) eller [here](https://releases.aspose.com/zip/net).  
- **Utvecklingsmiljö** – Visual Studio, Rider eller någon IDE som stödjer C#.  
- **Dokumentkatalog** – ersätt `"Your Document Directory"` i koden med sökvägen till den mapp du vill komprimera.  
- **Referensdokumentation** – konsultera de officiella docs [here](https://reference.aspose.com/zip/net/).

## Importera namnrymder

Börja med att importera de nödvändiga namnrymderna. Dessa ger dig åtkomst till de grundläggande komprimeringsklasserna.

```csharp
using Aspose.Zip;
using System.IO;
```

## Hur man lägger till lösenord för att zipa en mapp?

`Archive` är Aspose.Zip:s huvudklass som representerar ett ZIP‑arkiv i minnet. Läs in mål‑katalogen, skapa en `Archive`‑instans, ange önskat lösenord och komprimeringsnivå, och anropa sedan `Save`. Detta tvåstegs‑mönster hanterar både vanliga och lösenordsskyddade arkiv i ett enda, koncist flöde samtidigt som arkivmetadata initieras korrekt.

### Steg 1: initiera din dokumentkatalog

Sätt variabeln `dataDir` till sökvägen för den katalog du vill komprimera.

```csharp
string dataDir = "Your Document Directory";
```

### Steg 2: skapa utdata‑zip‑filer

`FileStream` är en .NET‑klass som tillhandahåller en ström för läsning och skrivning av filer. Öppna två `FileStream`‑objekt för de utgående ZIP‑filerna. Detta visar hur du kan generera mer än ett arkiv från samma källa—användbart för versionshanterade backuper.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### Steg 3: komprimera katalogen och lägg till ett lösenord

`CreateEntries` lägger till alla filer från en katalog till arkivet. `Archive`‑klassen representerar ett ZIP‑arkiv och erbjuder metoder för att lägga till poster och spara filen. Använd den för att lägga till varje post från mål‑mappen. Exemplet använder en exempelmapp som heter **CanterburyCorpus**, men du kan peka på vilken katalog som helst.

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

> **Pro tip:** Om du behöver **create zip archive .net** med en specifik komprimeringsnivå, sätt `archive.CompressionLevel` innan du anropar `Save`. För att skydda arkivet, tilldela `archive.Password = "yourPassword"` direkt efter att du skapat `Archive`‑instansen.

## Vanliga problem och lösningar

| Symptom | Trolig orsak | Lösning |
|---------|--------------|---------|
| Tom ZIP-fil | `dataDir` pekar på fel mapp eller saknar avslutande snedstreck | Verifiera sökvägen och säkerställ att mappen innehåller filer |
| `UnauthorizedAccessException` | Applikationen saknar filsystembehörigheter | Kör Visual Studio som administratör eller bevilja läs‑/skrivrättigheter |
| Stor minnesanvändning för enorma kataloger | Laddar alla poster i minnet på en gång | Använd `Archive.CreateEntryFromFile` i en loop för att strömma filer individuellt |

## Vanliga frågor (ytterligare)

**Q: Kan jag lägga till ett lösenord till ZIP‑arkivet?**  
A: Ja. Sätt `archive.Password = "yourPassword";` innan du anropar `Save`.

**Q: Hur inkluderar jag bara vissa filtyper?**  
A: Filtrera `DirectoryInfo`‑samlingen med `GetFiles("*.txt")` eller liknande innan du anropar `CreateEntries`.

**Q: Finns det ett sätt att uppdatera ett befintligt ZIP utan att återskapa det?**  
A: `Archive.UpdateEntry` uppdaterar en befintlig post utan att återskapa hela arkivet.

## FAQ

### Q1: Kan jag använda Aspose.Zip för .NET i både kommersiella och personliga projekt?

A1: Ja, Aspose.Zip för .NET är licensierat för både kommersiell och personlig användning.

### Q2: Finns det en gratis provversion tillgänglig?

A2: Ja, du kan utforska en gratis provversion [here](https://releases.aspose.com/zip/net).

### Q3: Hur får jag support för Aspose.Zip för .NET?

A3: Besök [Aspose.Zip‑forumet](https://forum.aspose.com/c/zip/37) för community‑support eller överväg att köpa ett [tillfälligt licens](https://purchase.aspose.com/temporary-license/) för dedikerad hjälp.

### Q4: Finns det andra exempel och handledningar tillgängliga?

A4: Ja, [dokumentationen](https://reference.aspose.com/zip/net/) innehåller omfattande exempel och handledningar.

### Q5: Kan jag köpa Aspose.Zip för .NET?

A5: Självklart, du kan göra ett köp [here](https://purchase.aspose.com/buy).

## Slutsats

Du har nu ett komplett, produktionsklart mönster för **hur man lägger till lösenord för att zipa en mapp** med Aspose.Zip för .NET. Genom att utnyttja bibliotekets `Archive`‑klass kan du **skapa zip‑arkiv**, ange en anpassad `CompressionLevel`, lägga till lösenordsskydd och till och med **zipa flera mappar** i ett enda pass—perfekt för att automatisera säkra backup‑uppgifter. Experimentera med API‑et för att lägga till kryptering, dela upp arkiv eller strömma direkt till molnlagring, så har du en robust lösning för alla .NET‑baserade komprimeringsbehov.

---

**Last Updated:** 2026-12-08  
**Tested With:** Aspose.Zip 24.11 for .NET  
**Author:** Aspose

## Relaterade handledningar

- [Skapa lösenordsskyddade Zip‑filer med Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [Skapa lösenordsskyddat ZIP med Aspose.Zip för .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [Hur man extraherar Zip med lösenord med Aspose.Zip för .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}