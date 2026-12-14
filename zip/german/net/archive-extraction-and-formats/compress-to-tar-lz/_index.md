---
date: 2026-12-14
description: Erfahren Sie, wie Sie Dateien zu einem tar archive hinzufügen und ein
  tar.lz‑File mit der Aspose.Zip for .NET API erstellen, wobei Single‑File‑ und Multi‑File‑Szenarien
  mit klaren Beispielen gezeigt werden.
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
linktitle: Komprimieren zu TarLz
og_description: Erfahren Sie, wie Sie Dateien zu einem tar archive hinzufügen und
  ein tar.lz‑Archiv mit Aspose.Zip for .NET generieren. Der Leitfaden zeigt Single‑File‑
  und Multi‑File‑Beispiele, Voraussetzungen und Fehlersuche‑Tipps.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Dateien zu einem tar-Archiv mit Aspose.Zip for .NET hinzufügen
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
title: Dateien zu einem tar-Archiv mit Aspose.Zip for .NET hinzufügen
url: /de/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Dateien zu einem Tar-Archiv mit Aspose.Zip für .NET hinzufügen

In der modernen .NET‑Entwicklung müssen Sie häufig **Dateien zu einem Tar‑Archiv hinzufügen** und es komprimieren, um die Bereitstellungsgröße und die Netzwerkübertragungszeiten zu reduzieren. Egal, ob Sie ein Backup vorbereiten, Ressourcen für einen Cloud‑Upload bündeln oder ein Distributionspaket erstellen – ein tar.lz‑Archiv bietet das Beste aus beiden Welten: einfache Dateigruppierung plus hochgradige LZ‑Kompression. Dieses Tutorial führt Sie Schritt für Schritt durch eine saubere, produktionsreife Implementierung mit Aspose.Zip für .NET.

## Schnelle Antworten
- **Welche Bibliothek sollte ich verwenden?** Aspose.Zip für .NET.  
- **Wie lange dauert die Implementierung?** Etwa 5‑10 Minuten für ein einfaches Beispiel.  
- **Benötige ich eine Lizenz?** Eine kostenlose Testversion funktioniert für Tests; für die Produktion ist eine kommerzielle Lizenz erforderlich.  
- **Welche .NET-Versionen werden unterstützt?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Kann ich mehrere Dateien gleichzeitig komprimieren?** Ja – einfach weitere Einträge hinzufügen, bevor Sie speichern.

## Wie fügt man Dateien zu einem Tar-Archiv mit Aspose.Zip für .NET hinzu?

Laden Sie Ihre Quelldateien, erstellen Sie eine `TarArchive`‑Instanz, fügen Sie jede Datei mit `CreateEntry` hinzu und schließen Sie mit `SaveLzipped` ab. Die `TarArchive`‑Klasse repräsentiert einen TAR‑Container, der mehrere Dateien halten kann. Die `CreateEntry`‑Methode fügt dem Archiv einen Dateieintrag hinzu. Die Bibliothek baut die TAR‑Struktur auf und wendet intern LZMA‑Kompression an, sodass Sie mit wenigen Codezeilen eine einzelne `*.tar.lz`‑Datei erhalten. Das funktioniert konsistent unter Windows, Linux und macOS ohne native Abhängigkeiten.

## Was ist tar.lz-Kompression?

`tar.lz` ist ein TAR‑Archiv, das mit dem LZMA‑Algorithmus (oft einfach **LZ** genannt) komprimiert wurde. Es kombiniert die Einfachheit der Dateigruppierung von TAR mit dem hohen Kompressionsverhältnis von LZ und ist ideal für Backups, Paketdistributionen oder jede Situation, in der Bandbreite wichtig ist.

## Warum Aspose.Zip für .NET verwenden?

Aspose.Zip bietet eine rein verwaltete, plattformübergreifende Lösung, die TAR-, ZIP- und LZ‑basierte Archive ohne externe Werkzeuge erstellt, **35+ Archivformate** unterstützt und bis zu **30 % bessere Kompression** bei großen Dateien liefert. Die Bibliothek bietet zudem detaillierte Ausnahmen für robustes Fehlermanagement, lässt sich nahtlos in .NET‑Logging‑Frameworks integrieren und stellt Fortschrittsereignisse für langlaufende Vorgänge bereit.

## Voraussetzungen
- **Aspose.Zip für .NET** Bibliothek – laden Sie sie von der [Aspose.Zip .NET Download‑Seite](https://releases.aspose.com/zip/net/) herunter.  
- Ein Ordner, der die zu archivierenden Dateien enthält. Der Pfad zu diesem Ordner wird in der Variablen `dataDir` gespeichert (Sie setzen ihn in Schritt 3).

## Namespaces importieren
Fügen Sie die erforderlichen Namespaces hinzu, damit der Compiler die Klassen findet, die wir verwenden werden.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Wie man ein tar.lz-Archiv erstellt – Schritt‑für‑Schritt‑Anleitung

### Schritt 1: Einzelne Datei komprimieren
Die `TarArchive`‑Klasse ist das oberste Objekt von Aspose.Zip, das eine einzelne TAR‑Datei im Speicher repräsentiert.  

**Erklärung**

- `new TarArchive()` erstellt einen leeren TAR‑Container.  
- `CreateEntry` fügt die Datei `alice29.txt` aus Ihrem `dataDir` hinzu.  
- `SaveLzipped` schreibt das Archiv auf die Festplatte und wendet LZ‑Kompression an, wodurch `archive.tar.lz` entsteht.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Schritt 2: Mehrere Dateien in einem Archiv komprimieren
`CreateEntry` fügt dem Archiv einen neuen Dateieintrag hinzu. Sie können es wiederholt aufrufen, um beliebig viele Dateien zu bündeln.  

**Erklärung**

- Der Code folgt dem gleichen Muster wie Schritt 1, fügt jedoch einen zweiten Eintrag (`lcet10.txt`) hinzu.  
- Sie können `CreateEntry` beliebig oft wiederholen; die Bibliothek verwaltet automatisch die interne TAR‑Struktur.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Schritt 3: Dokumentverzeichnis angeben
Setzen Sie `dataDir` auf einen vollqualifizierten Ordnerpfad, z. B. `@"C:\MyFiles\"`. Das Verzeichnis in einer Variablen zu halten, macht den Code wiederverwendbar und leichter zu warten.

```csharp
string dataDir = "Your Document Directory";
```

## Wie komprimiere ich tar.lz-Dateien mit Aspose.Zip für .NET?

Instanziieren Sie ein `TarArchive`, fügen Sie jede Quelldatei mit `CreateEntry` hinzu und rufen Sie anschließend `SaveLzipped` auf. Die API übernimmt das Stream‑Buffering und die LZMA‑Kompression, sodass Sie eine kompakte `*.tar.lz`‑Datei erhalten, ohne Zwischendateien auf die Festplatte schreiben zu müssen.

## Wie erstelle ich ein tar.lz-Archiv mit Aspose.Zip für .NET?

Erzeugen Sie ein `TarArchive`‑Objekt, füttern Sie es mit den gewünschten Dateien über `CreateEntry` und rufen Sie schließlich `SaveLzipped` auf. Die Methode schreibt das komprimierte Archiv direkt an den Zielort und unterstützt Archive bis zu **2 GB**, ohne den gesamten Inhalt in den Speicher zu laden.

## Häufige Fallstricke & Fehlerbehebung
| Symptom | Wahrscheinliche Ursache | Lösung |
|---------|--------------------------|--------|
| `FileNotFoundException` beim Ausführen des Beispiels | `dataDir` verweist auf einen nicht existierenden Ordner oder der Dateiname ist falsch geschrieben | Überprüfen Sie den Pfad und die Dateinamen; verwenden Sie `Path.Combine` zur Sicherheit. |
| Ausgabedatei ist **0 KB** | `archive.SaveLzipped` wurde aufgerufen, bevor Einträge hinzugefügt wurden | Stellen Sie sicher, dass mindestens ein `CreateEntry`‑Aufruf vor `SaveLzipped` erfolgt. |
| Kompression scheint langsam zu sein | Große Dateien mit Standard‑Puffergröße | Erwägen Sie, Dateien in Teilen zu verarbeiten oder asynchrones I/O zu verwenden, wenn die Leistung kritisch ist. |

## Häufig gestellte Fragen

**F:** Kann ich Dateien beliebiger Größe mit Aspose.Zip für .NET komprimieren?  
**A:** Ja, die Bibliothek verarbeitet sowohl kleine als auch sehr große Dateien; sie kann Archive bis zu **2 GB** verarbeiten, ohne das gesamte Archiv in den Speicher zu laden.

**F:** Ist der Code mit der neuesten Aspose.Zip‑Version kompatibel?  
**A:** Das Beispiel richtet sich an die aktuelle Version; halten Sie das NuGet‑Paket stets auf dem neuesten Stand, um Fehlerkorrekturen und neue Funktionen zu erhalten.

**F:** Gibt es Lizenzüberlegungen?  
**A:** Für den Produktionseinsatz ist eine kommerzielle Lizenz erforderlich. Siehe die Lizenzdetails auf der [Aspose-Website](https://purchase.aspose.com/buy).

**F:** Kann ich das in einem kommerziellen Projekt verwenden?  
**A:** Absolut – sobald Sie eine gültige Lizenz besitzen, können Sie die Bibliothek in jede kommerzielle Anwendung einbinden.

**F:** Wo bekomme ich Hilfe, wenn ich auf Probleme stoße?  
**A:** Besuchen Sie das [Aspose.Zip‑Forum](https://forum.aspose.com/c/zip/37) für Community‑Support und offizielle Unterstützung.

**Letzte Aktualisierung:** 2026-12-14  
**Getestet mit:** Aspose.Zip für .NET (neueste Version)  
**Autor:** Aspose  

## Verwandte Tutorials

- [Tar-Archiv erstellen und Dateien zu Tar hinzufügen mit Aspose.Zip für .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Wie man Tar komprimiert und TarBz2 mit Aspose.Zip für .NET erstellt](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Dateien zu Tar hinzufügen und tarxz-Archiv mit Aspose.Zip erstellen](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}