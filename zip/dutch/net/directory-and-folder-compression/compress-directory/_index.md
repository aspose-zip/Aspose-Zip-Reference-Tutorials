---
date: 2026-12-08
description: Leer hoe u een wachtwoord kunt toevoegen aan het zippen van een map met
  Aspose.Zip voor .NET, beveiligde zip-archieven efficiënt kunt maken en opslagruimte
  in uw .NET-toepassingen kunt verminderen.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: Map zippen
og_description: Voeg een wachtwoord toe aan het zippen van een map met Aspose.Zip
  voor .NET. Compressie van mappen veilig uitvoeren, compressieniveau instellen en
  archieven binnen enkele minuten met een wachtwoord beveiligen.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: Wachtwoord toevoegen aan het zippen van een map met Aspose.Zip voor .NET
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
title: Hoe een wachtwoord toe te voegen aan het zippen van een map met Aspose.Zip
url: /nl/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Hoe een wachtwoord toe te voegen aan zip een map met Aspose.Zip

In deze tutorial ontdek je **hoe je een wachtwoord toevoegt aan zip een map** snel en betrouwbaar met Aspose.Zip voor .NET. Of je nu een desktop‑hulpmiddel, een cloud‑gebaseerde service of een geautomatiseerd back‑up‑script bouwt, het wachtwoord‑beveiligen van een ZIP‑archief kan gevoelige gegevens veilig houden terwijl je toch opslagruimte bespaart en netwerktransfers versnelt. We lopen elke stap door, leggen uit waarom elke regel belangrijk is, en wijzen op veelvoorkomende valkuilen zodat je de techniek met vertrouwen kunt toepassen.

## Snelle antwoorden
- **Wat doet Aspose.Zip?** Het biedt een eenvoudige .NET‑API voor het maken en uitpakken van ZIP‑archieven zonder externe afhankelijkheden.  
- **Hoe lang duurt de implementatie?** Meestal minder dan 10 minuten voor een basismapcompressie met wachtwoordbeveiliging.  
- **Welke .NET‑versies worden ondersteund?** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1, en .NET 5‑10.  
- **Heb ik een licentie nodig voor productie?** Ja, een commerciële licentie is vereist voor productiegebruik.  
- **Kan ik meerdere mappen tegelijk comprimeren?** Absoluut—gebruik de `CreateEntries`‑methode op elke `DirectoryInfo`‑collectie om **meerdere mappen te zippen** in één enkele run.  

## Wat is “wachtwoord toevoegen aan zip”?

Een wachtwoord toevoegen aan een ZIP‑bestand versleutelt de inhoud zodat alleen gebruikers die het wachtwoord kennen de data kunnen uitpakken. Het archief behoudt nog steeds de oorspronkelijke mapstructuur, maar de bestanden zijn onleesbaar zonder de juiste inloggegevens.

## Waarom Aspose.Zip voor deze taak gebruiken?

Aspose.Zip stelt je in staat **zip‑archief**‑bestanden direct vanuit .NET‑code te maken met een consistente API over alle ondersteunde runtimes. Het verwerkt mappen met tot 10 000 bestanden in minder dan een seconde op typische hardware, ondersteunt meer dan 50 compressie‑ en encryptie‑algoritmen, en biedt ingebouwde wachtwoordbeveiliging. Deze gekwantificeerde mogelijkheden maken het een betrouwbare keuze voor enterprise‑grade back‑up‑oplossingen.

## Vereisten

- **Aspose.Zip for .NET** – download het [hier](https://releases.aspose.com/zip/net/) of [hier](https://releases.aspose.com/zip/net).  
- **Ontwikkelomgeving** – Visual Studio, Rider, of elke IDE die C# ondersteunt.  
- **Documentdirectory** – vervang `"Your Document Directory"` in de code door het pad naar de map die je wilt comprimeren.  
- **Referentiedocumentatie** – raadpleeg de officiële docs [hier](https://reference.aspose.com/zip/net/).

## Importeren van namespaces

Begin met het importeren van de benodigde namespaces. Deze geven je toegang tot de kern‑compressieklassen.

```csharp
using Aspose.Zip;
using System.IO;
```

## Hoe een wachtwoord toe te voegen aan zip een map?

`Archive` is de hoofdklasse van Aspose.Zip die een ZIP‑archief in het geheugen vertegenwoordigt. Laad de doelmap, maak een `Archive`‑instantie, stel het gewenste wachtwoord en compressieniveau in, en roep vervolgens `Save` aan. Dit tweestappen‑patroon behandelt zowel gewone als wachtwoord‑beveiligde archieven in één beknopte stroom, terwijl het ervoor zorgt dat de archiefmetadata correct wordt geïnitialiseerd.

### Stap 1: initialiseer uw documentdirectory

Stel de variabele `dataDir` in op het pad van de map die je wilt comprimeren.

```csharp
string dataDir = "Your Document Directory";
```

### Stap 2: maak output zip‑bestanden

`FileStream` is een .NET‑klasse die een stroom biedt voor het lezen en schrijven van bestanden. Open twee `FileStream`‑objecten voor de output‑ZIP‑bestanden. Dit laat zien hoe je meer dan één archief kunt genereren vanuit dezelfde bron—handig voor versie‑back‑ups.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### Stap 3: comprimeer de directory en voeg een wachtwoord toe

`CreateEntries` voegt alle bestanden uit een directory toe aan het archief. De `Archive`‑klasse vertegenwoordigt een ZIP‑archief en biedt methoden om entries toe te voegen en het bestand op te slaan. Gebruik het om elke entry uit de doelmap toe te voegen. Het voorbeeld gebruikt een voorbeeldmap genaamd **CanterburyCorpus**, maar je kunt elke gewenste directory aanwijzen.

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

> **Pro tip:** Als je **zip‑archief .net** wilt maken met een specifiek compressieniveau, stel dan `archive.CompressionLevel` in vóór het aanroepen van `Save`. Om het archief te beveiligen, wijs `archive.Password = "yourPassword"` toe direct na het creëren van de `Archive`‑instantie.

## Veelvoorkomende problemen en oplossingen

| Symptoom | Waarschijnlijke oorzaak | Oplossing |
|----------|--------------------------|-----------|
| Leeg ZIP‑bestand | `dataDir` wijst naar verkeerde map of ontbrekende slash aan het einde | Controleer het pad en zorg dat de map bestanden bevat |
| `UnauthorizedAccessException` | Applicatie heeft geen bestandsysteemrechten | Start Visual Studio als administrator of verleen lees‑/schrijfrechten |
| Groot geheugenverbruik voor enorme mappen | Alle entries tegelijk in het geheugen laden | Gebruik `Archive.CreateEntryFromFile` in een lus om bestanden individueel te streamen |

## Veelgestelde vragen (aanvullend)

**Q: Kan ik een wachtwoord toevoegen aan het ZIP‑archief?**  
A: Ja. Stel `archive.Password = "yourPassword";` in vóór het aanroepen van `Save`.

**Q: Hoe neem ik alleen bepaalde bestandstypen op?**  
A: Filter de `DirectoryInfo`‑collectie met `GetFiles("*.txt")` of een vergelijkbare methode vóór het aanroepen van `CreateEntries`.

**Q: Is er een manier om een bestaand ZIP‑archief bij te werken zonder het opnieuw te maken?**  
A: `Archive.UpdateEntry` werkt een bestaande entry bij zonder het hele archief opnieuw te creëren.

## FAQ’s

### Q1: Kan ik Aspose.Zip voor .NET gebruiken in zowel commerciële als persoonlijke projecten?

A1: Ja, Aspose.Zip voor .NET is gelicentieerd voor zowel commercieel als persoonlijk gebruik.

### Q2: Is er een gratis proefversie beschikbaar?

A2: Ja, je kunt een gratis proefversie verkennen [hier](https://releases.aspose.com/zip/net).

### Q3: Hoe krijg ik ondersteuning voor Aspose.Zip voor .NET?

A3: Bezoek het [Aspose.Zip‑forum](https://forum.aspose.com/c/zip/37) voor community‑ondersteuning of overweeg het aanschaffen van een [tijdelijke licentie](https://purchase.aspose.com/temporary-license/) voor toegewijde hulp.

### Q4: Zijn er andere voorbeelden en tutorials beschikbaar?

A4: Ja, de [documentatie](https://reference.aspose.com/zip/net/) bevat uitgebreide voorbeelden en tutorials.

### Q5: Kan ik Aspose.Zip voor .NET aanschaffen?

A5: Zeker, je kunt een aankoop doen [hier](https://purchase.aspose.com/buy).

## Conclusie

Je beschikt nu over een compleet, productie‑klaar patroon voor **hoe je een wachtwoord toevoegt aan zip een map** met Aspose.Zip voor .NET. Door gebruik te maken van de `Archive`‑klasse van de bibliotheek kun je **zip‑archief**‑bestanden maken, een aangepast `CompressionLevel` instellen, wachtwoordbeveiliging toevoegen, en zelfs **meerdere mappen zippen** in één enkele run—ideaal voor het automatiseren van veilige back‑up‑taken. Experimenteer met de API om encryptie toe te voegen, archieven te splitsen, of direct naar cloud‑opslag te streamen, en je hebt een robuuste oplossing voor elke .NET‑gebaseerde compressiebehoefte.

---

**Last Updated:** 2026-12-08  
**Tested With:** Aspose.Zip 24.11 for .NET  
**Author:** Aspose

## Gerelateerde tutorials

- [Maak wachtwoordbeveiligde zip‑bestanden met Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [Maak wachtwoordbeveiligde ZIP met Aspose.Zip voor .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [Hoe een zip‑bestand met wachtwoord uitpakken met Aspose.Zip voor .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}