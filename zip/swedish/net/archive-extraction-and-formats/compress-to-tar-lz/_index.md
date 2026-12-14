---
date: 2026-12-14
description: Lär dig hur du lägger till filer i ett tar‑arkiv och skapar en tar.lz‑fil
  med Aspose.Zip for .NET API, med exempel på enkelfil‑ och multifils‑scenarier samt
  tydliga exempel.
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
linktitle: Komprimering till TarLz
og_description: Lär dig hur du lägger till filer i ett tar‑arkiv och genererar ett
  tar.lz‑arkiv med Aspose.Zip for .NET. Guiden visar exempel på enkelfil‑ och multifils‑scenarier,
  förutsättningar och felsökningstips.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Lägg till filer i tar‑arkiv med Aspose.Zip for .NET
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
title: Lägg till filer i tar‑arkiv med Aspose.Zip for .NET
url: /sv/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Lägg till filer i tar-arkiv med Aspose.Zip för .NET

I modern .NET‑utveckling behöver du ofta **lägga till filer i ett tar‑arkiv** och komprimera det för att minska distributionsstorlek och nätverkstransfer. Oavsett om du förbereder en backup, paketerar resurser för en molnuppladdning eller skapar ett distributionspaket, ger ett tar.lz‑arkiv dig det bästa av två världar: enkel filgruppering plus högkomprimerande LZ‑kompression. Denna handledning guidar dig genom en ren, produktionsklar implementation med Aspose.Zip för .NET.

## Snabba svar
- **Vilket bibliotek bör jag använda?** Aspose.Zip för .NET.  
- **Hur lång tid tar implementeringen?** Omkring 5‑10 minuter för ett grundexempel.  
- **Behöver jag en licens?** En gratis provversion fungerar för testning; en kommersiell licens krävs för produktion.  
- **Vilka .NET‑versioner stöds?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Kan jag komprimera flera filer samtidigt?** Ja – lägg bara till fler poster innan du sparar.

## Hur man lägger till filer i tar-arkiv med Aspose.Zip för .NET?

Läs in dina källfiler, skapa en `TarArchive`‑instans, lägg till varje fil med `CreateEntry` och avsluta med att anropa `SaveLzipped`. Klassen `TarArchive` representerar en TAR‑behållare som kan hålla flera filer. Metoden `CreateEntry` lägger till en filpost i arkivet. Biblioteket bygger TAR‑strukturen och applicerar LZMA‑komprimering internt, vilket levererar en enda `*.tar.lz`‑fil på bara några kodrader. Detta fungerar konsekvent på Windows, Linux och macOS utan några inhemska beroenden.

## Vad är tar.lz‑komprimering?

`tar.lz` är ett TAR‑arkiv som har komprimerats med LZMA‑algoritmen (ofta bara kallad **LZ**). Det kombinerar enkelheten i TAR:s filgruppering med den höga komprimeringsgraden hos LZ, vilket gör det idealiskt för backup‑filer, paketdistribution eller alla scenarier där bandbredden är kritisk.

## Varför använda Aspose.Zip för .NET?

Aspose.Zip erbjuder en ren‑hanterad, plattformsoberoende lösning som skapar TAR, ZIP och LZ‑baserade arkiv utan externa verktyg, stödjer **35+ arkivformat** och levererar upp till **30 % bättre komprimering** på stora filer. Biblioteket ger också detaljerade undantag för robust felhantering, integreras smidigt med .NET‑loggningsramverk och tillhandahåller förlopps‑händelser för långvariga operationer.

## Förutsättningar
- **Aspose.Zip för .NET**‑biblioteket – ladda ner det från [Aspose.Zip .NET nedladdningssida](https://releases.aspose.com/zip/net/).  
- En mapp som innehåller filerna du vill arkivera. Sökvägen till denna mapp kommer att lagras i variabeln `dataDir` (du sätter den i steg 3).

## Importera namnrymder
Lägg till de nödvändiga namnrymderna så att kompilatorn vet var klasserna vi ska använda finns.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Så skapar du tar.lz-arkiv – steg‑för‑steg guide

### Steg 1: komprimera en enda fil
Klassen `TarArchive` är Aspose.Zip:s top‑level‑objekt som representerar en enda TAR‑fil i minnet.  

**Förklaring**

- `new TarArchive()` skapar en tom TAR‑behållare.  
- `CreateEntry` lägger till filen `alice29.txt` från din `dataDir`.  
- `SaveLzipped` skriver arkivet till disk och tillämpar LZ‑komprimering, vilket producerar `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Steg 2: komprimera flera filer i ett arkiv
`CreateEntry` lägger till en ny filpost i arkivet. Du kan anropa den upprepade gånger för att paketera så många filer som behövs.  

**Förklaring**

- Koden följer samma mönster som Steg 1, men lägger till ett andra inlägg (`lcet10.txt`).  
- Du kan upprepa `CreateEntry` så många gånger som behövs; biblioteket underhåller automatiskt den interna TAR‑strukturen.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Steg 3: ange din dokumentkatalog
Sätt `dataDir` till en fullständigt kvalificerad mapp‑sökväg, t.ex. `@"C:\MyFiles\"`. Att hålla katalogen i en variabel gör koden återanvändbar och enklare att underhålla.

```csharp
string dataDir = "Your Document Directory";
```

## Hur man komprimerar tar.lz-filer med Aspose.Zip för .NET?

Instansiera ett `TarArchive`, lägg till varje källfil med `CreateEntry` och anropa sedan `SaveLzipped`. API‑et hanterar strömbuffring och LZMA‑komprimering, så du får en kompakt `*.tar.lz`‑fil utan att skriva mellanfiler till disk.

## Hur man skapar tar.lz-arkiv med Aspose.Zip för .NET?

Skapa ett `TarArchive`‑objekt, mata in de önskade filerna via `CreateEntry` och anropa slutligen `SaveLzipped`. Metoden skriver det komprimerade arkivet direkt till målplatsen och stödjer arkiv upp till **2 GB** utan att ladda hela innehållet i minnet.

## Vanliga fallgropar & felsökning
| Symptom | Trolig orsak | Åtgärd |
|---------|--------------|-----|
| `FileNotFoundException` när du kör exempelprogrammet | `dataDir` pekar på en icke‑existerande mapp eller filnamnet är felstavat | Verifiera sökvägen och filnamnen; använd `Path.Combine` för säkerhet. |
| Utdatafilen är **0 KB** | `archive.SaveLzipped` anropades innan några poster lades till | Se till att minst ett `CreateEntry`‑anrop föregår `SaveLzipped`. |
| Komprimeringen verkar långsam | Stora filer med standardbuffertstorlek | Överväg att bearbeta filer i bitar eller använda asynkron I/O om prestanda är kritisk. |

## Vanliga frågor

**Q:** Kan jag komprimera filer av vilken storlek som helst med Aspose.Zip för .NET?  
A: Ja, biblioteket hanterar både små och mycket stora filer; det kan bearbeta arkiv upp till **2 GB** utan att ladda hela arkivet i minnet.

**Q:** Är koden kompatibel med den senaste Aspose.Zip‑utgåvan?  
A: Exemplet riktar sig mot den aktuella versionen; håll alltid NuGet‑paketet uppdaterat för buggfixar och nya funktioner.

**Q:** Finns det licensrelaterade överväganden?  
A: En kommersiell licens krävs för produktionsanvändning. Se licensdetaljerna på [Aspose‑webbplatsen](https://purchase.aspose.com/buy).

**Q:** Kan jag använda detta i ett kommersiellt projekt?  
A: Absolut – så snart du har en giltig licens kan du bädda in biblioteket i vilket kommersiellt program som helst.

**Q:** Var kan jag få hjälp om jag stöter på problem?  
A: Besök [Aspose.Zip‑forumet](https://forum.aspose.com/c/zip/37) för gemenskapsstöd och officiell hjälp.

---

**Senast uppdaterad:** 2026-12-14  
**Testat med:** Aspose.Zip för .NET (senaste versionen)  
**Författare:** Aspose  

---

## Relaterade handledningar

- [Skapa tar-arkiv och lägg till filer i tar med Aspose.Zip för .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Hur man komprimerar tar och skapar TarBz2 med Aspose.Zip för .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Lägg till filer i tar och skapa tarxz-arkiv med Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}