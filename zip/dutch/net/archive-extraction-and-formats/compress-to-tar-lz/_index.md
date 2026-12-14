---
date: 2026-12-14
description: Leer hoe u bestanden kunt toevoegen aan een tar-archief en een tar.lz‑bestand
  kunt maken met de Aspose.Zip voor .NET‑API, met voorbeelden voor zowel één‑bestand‑
  als meerdere‑bestanden scenario's.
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
linktitle: Comprimeren naar TarLz
og_description: Leer hoe u bestanden kunt toevoegen aan een tar-archief en een tar.lz‑archief
  kunt genereren met Aspose.Zip voor .NET. De gids toont voorbeelden voor één‑bestand‑
  en meerdere‑bestanden, vereisten en tips voor probleemoplossing.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Bestanden toevoegen aan tar-archief met Aspose.Zip voor .NET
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
title: Bestanden toevoegen aan tar-archief met Aspose.Zip voor .NET
url: /nl/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Bestanden toevoegen aan tar-archief met Aspose.Zip voor .NET

In moderne .NET-ontwikkeling moet je vaak **bestanden toevoegen aan een tar-archief** en het comprimeren om de implementatiegrootte en netwerktijd te verkleinen. Of je nu een back‑up voorbereidt, resources bundelt voor een cloud‑upload, of een distributiepakket maakt, een tar.lz‑archief biedt het beste van beide werelden: eenvoudige bestandsgroepering plus hoge compressieverhouding met LZ. Deze tutorial leidt je door een nette, productie‑klare implementatie met Aspose.Zip voor .NET.

## Snelle antwoorden
- **Welke bibliotheek moet ik gebruiken?** Aspose.Zip for .NET.  
- **Hoe lang duurt de implementatie?** About 5‑10 minutes for a basic example.  
- **Heb ik een licentie nodig?** A free trial works for testing; a commercial license is required for production.  
- **Welke .NET‑versies worden ondersteund?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Kan ik meerdere bestanden tegelijk comprimeren?** Yes – just add more entries before saving.

## Hoe bestanden toevoegen aan een tar-archief met Aspose.Zip voor .NET?

Laad je bronbestanden, maak een `TarArchive`‑instantie, voeg elk bestand toe met `CreateEntry` en rond af door `SaveLzipped` aan te roepen. De `TarArchive`‑klasse vertegenwoordigt een TAR‑container die meerdere bestanden kan bevatten. De `CreateEntry`‑methode voegt een bestandsvermelding toe aan het archief. De bibliotheek bouwt de TAR‑structuur op en past intern LZMA‑compressie toe, waardoor een enkel `*.tar.lz`‑bestand ontstaat in slechts een paar regels code. Dit werkt consistent op Windows, Linux en macOS zonder native afhankelijkheden.

## Wat is tar.lz‑compressie?

`tar.lz` is een TAR‑archief dat gecomprimeerd is met het LZMA‑algoritme (vaak simpelweg **LZ** genoemd). Het combineert de eenvoud van TAR‑bestandsgroepering met de hoge compressieverhouding van LZ, waardoor het ideaal is voor back‑upbestanden, pakketdistributie of elke situatie waarin bandbreedte belangrijk is.

## Waarom Aspose.Zip voor .NET gebruiken?

Aspose.Zip biedt een puur beheerde, cross‑platform oplossing die TAR-, ZIP- en LZ‑gebaseerde archieven maakt zonder externe tools, ondersteunt **35+ archiefformaten** en levert tot **30 % betere compressie** bij grote bestanden. De bibliotheek biedt ook gedetailleerde uitzonderingen voor robuuste foutafhandeling, integreert soepel met .NET‑logframeworks en levert voortgangs‑events voor langdurige bewerkingen.

## Voorvereisten
- **Aspose.Zip for .NET**‑bibliotheek – download deze van de [Aspose.Zip .NET downloadpagina](https://releases.aspose.com/zip/net/).  
- Een map die de bestanden bevat die je wilt archiveren. Het pad naar deze map wordt opgeslagen in de variabele `dataDir` (je stelt deze in stap 3).

## Namespaces importeren
Voeg de benodigde namespaces toe zodat de compiler weet waar de klassen die we gaan gebruiken zich bevinden.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Hoe een tar.lz‑archief maken – stapsgewijze handleiding

### Stap 1: één bestand comprimeren
De `TarArchive`‑klasse is het top‑level object van Aspose.Zip dat een enkel TAR‑bestand in het geheugen vertegenwoordigt.

**Uitleg**

- `new TarArchive()` maakt een lege TAR‑container.  
- `CreateEntry` voegt het bestand `alice29.txt` uit je `dataDir` toe.  
- `SaveLzipped` schrijft het archief naar schijf en past LZ‑compressie toe, waardoor `archive.tar.lz` ontstaat.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Stap 2: meerdere bestanden comprimeren in één archief
`CreateEntry` voegt een nieuwe bestandsvermelding toe aan het archief. Je kunt het herhaaldelijk aanroepen om zoveel bestanden te bundelen als nodig.

**Uitleg**

- De code volgt hetzelfde patroon als stap 1, maar voegt een tweede vermelding toe (`lcet10.txt`).  
- Je kunt `CreateEntry` zo vaak herhalen als nodig; de bibliotheek onderhoudt automatisch de interne TAR‑structuur.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Stap 3: specificeer je documentdirectory
Stel `dataDir` in op een volledig gekwalificeerd mappad, bijv. `@"C:\MyFiles\"`. Het bewaren van de directory in een variabele maakt de code herbruikbaar en makkelijker te onderhouden.

```csharp
string dataDir = "Your Document Directory";
```

## Hoe tar.lz‑bestanden comprimeren met Aspose.Zip voor .NET?

Instantieer een `TarArchive`, voeg elk bronbestand toe met `CreateEntry` en roep vervolgens `SaveLzipped` aan. De API behandelt stream‑buffering en LZMA‑compressie, zodat je een compact `*.tar.lz`‑bestand krijgt zonder tussenliggende bestanden naar schijf te schrijven.

## Hoe een tar.lz‑archief maken met Aspose.Zip voor .NET?

Maak een `TarArchive`‑object, voed het met de gewenste bestanden via `CreateEntry` en roep tenslotte `SaveLzipped` aan. De methode schrijft het gecomprimeerde archief direct naar de doellocatie en ondersteunt archieven tot **2 GB** zonder de volledige inhoud in het geheugen te laden.

## Veelvoorkomende valkuilen & probleemoplossing
| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| `FileNotFoundException` bij het uitvoeren van het voorbeeld | `dataDir` verwijst naar een niet‑bestaande map of de bestandsnaam is verkeerd gespeld | Controleer het pad en de bestandsnamen; gebruik `Path.Combine` voor de veiligheid. |
| Uitvoerbestand is **0 KB** | `archive.SaveLzipped` werd aangeroepen voordat er vermeldingen waren toegevoegd | Zorg dat er minstens één `CreateEntry`‑aanroep plaatsvindt vóór `SaveLzipped`. |
| Compressie lijkt traag | Grote bestanden met de standaard buffer‑grootte | Overweeg bestanden in delen te verwerken of asynchrone I/O te gebruiken als prestaties cruciaal zijn. |

## Veelgestelde vragen

**Q:** Kan ik bestanden van elke grootte comprimeren met Aspose.Zip voor .NET?  
A: Ja, de bibliotheek verwerkt zowel kleine als zeer grote bestanden; hij kan archieven tot **2 GB** verwerken zonder het hele archief in het geheugen te laden.

**Q:** Is de code compatibel met de nieuwste Aspose.Zip‑release?  
A: Het voorbeeld richt zich op de huidige versie; houd het NuGet‑pakket altijd up‑to‑date voor bug‑fixes en nieuwe functionaliteit.

**Q:** Zijn er licentie‑overwegingen?  
A: Een commerciële licentie is vereist voor productiegebruik. Zie de licentie‑details op de [Aspose‑website](https://purchase.aspose.com/buy).

**Q:** Kan ik dit gebruiken in een commercieel project?  
A: Absoluut – zodra je een geldige licentie hebt, kun je de bibliotheek in elke commerciële applicatie integreren.

**Q:** Waar kan ik hulp krijgen als ik problemen ondervind?  
A: Bezoek het [Aspose.Zip‑forum](https://forum.aspose.com/c/zip/37) voor community‑ondersteuning en officiële assistentie.

---

**Laatst bijgewerkt:** 2026-12-14  
**Getest met:** Aspose.Zip for .NET (latest release)  
**Auteur:** Aspose  

---

## Gerelateerde tutorials

- [Maak tar-archief en voeg bestanden toe aan tar met Aspose.Zip voor .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Hoe tar comprimeren en TarBz2 maken met Aspose.Zip voor .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Bestanden toevoegen aan tar en tarxz-archief maken met Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}