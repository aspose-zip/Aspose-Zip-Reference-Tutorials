---
date: 2026-12-14
description: Scopri come aggiungere file a un archivio tar e creare un file tar.lz
  utilizzando l'API Aspose.Zip per .NET, coprendo scenari a file singolo e multi‑file
  con esempi chiari.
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
linktitle: Compressione in TarLz
og_description: Scopri come aggiungere file a un archivio tar e generare un archivio
  tar.lz utilizzando Aspose.Zip per .NET. La guida mostra esempi a file singolo e
  multi‑file, prerequisiti e suggerimenti per la risoluzione dei problemi.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Aggiungere file a un archivio tar con Aspose.Zip per .NET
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
title: Aggiungere file a un archivio tar con Aspose.Zip per .NET
url: /it/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aggiungere file a un archivio tar con Aspose.Zip per .NET

Nello sviluppo .NET moderno, spesso è necessario **aggiungere file a un archivio tar** e comprimerlo per ridurre le dimensioni di distribuzione e i tempi di trasferimento in rete. Che tu stia preparando un backup, raggruppando risorse per un upload su cloud, o creando un pacchetto di distribuzione, un archivio tar.lz ti offre il meglio di entrambi i mondi: semplice raggruppamento di file più compressione LZ ad alto rapporto. Questo tutorial ti guida attraverso un'implementazione pulita e pronta per la produzione usando Aspose.Zip per .NET.

## Risposte rapide
- **Quale libreria dovrei usare?** Aspose.Zip for .NET.  
- **Quanto tempo richiede l'implementazione?** About 5‑10 minutes for a basic example.  
- **Ho bisogno di una licenza?** A free trial works for testing; a commercial license is required for production.  
- **Quali versioni di .NET sono supportate?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Posso comprimere più file contemporaneamente?** Yes – just add more entries before saving.

## Come aggiungere file a un archivio tar usando Aspose.Zip per .NET?

Carica i tuoi file di origine, crea un'istanza `TarArchive`, aggiungi ogni file con `CreateEntry` e termina chiamando `SaveLzipped`. La classe `TarArchive` rappresenta un contenitore TAR che può contenere più file. Il metodo `CreateEntry` aggiunge una voce di file all'archivio. La libreria costruisce la struttura TAR e applica internamente la compressione LZMA, producendo un unico file `*.tar.lz` in poche righe di codice. Questo funziona in modo coerente su Windows, Linux e macOS senza dipendenze native.

## Cos'è la compressione tar.lz?

`tar.lz` è un archivio TAR compresso usando l'algoritmo LZMA (spesso indicato semplicemente come **LZ**). Combina la semplicità del raggruppamento di file di TAR con l'elevato rapporto di compressione di LZ, rendendolo ideale per file di backup, distribuzione di pacchetti o qualsiasi scenario in cui la larghezza di banda è importante.

## Perché usare Aspose.Zip per .NET?

Aspose.Zip fornisce una soluzione pure‑managed, cross‑platform che crea archivi TAR, ZIP e basati su LZ senza strumenti esterni, supporta **oltre 35 formati di archivio**, e offre fino a **30 % di compressione migliore** su file di grandi dimensioni. La libreria offre anche eccezioni dettagliate per una gestione robusta degli errori, si integra senza problemi con i framework di logging .NET, e fornisce eventi di avanzamento per operazioni a lunga durata.

## Prerequisiti
- **Aspose.Zip for .NET** library – scaricala dalla [Aspose.Zip .NET download page](https://releases.aspose.com/zip/net/).  
- Una cartella che contiene i file che desideri archiviare. Il percorso di questa cartella sarà memorizzato nella variabile `dataDir` (la imposterai nel Passo 3).

## Importare gli spazi dei nomi
Aggiungi gli spazi dei nomi richiesti affinché il compilatore sappia dove trovare le classi che utilizzeremo.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Come creare un archivio tar.lz – guida passo‑passo

### Passo 1: comprimere un singolo file
La classe `TarArchive` è l'oggetto di livello superiore di Aspose.Zip che rappresenta un singolo file TAR in memoria.  

**Spiegazione**

- `new TarArchive()` crea un contenitore TAR vuoto.  
- `CreateEntry` aggiunge il file `alice29.txt` dalla tua `dataDir`.  
- `SaveLzipped` scrive l'archivio su disco e applica la compressione LZ, producendo `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Passo 2: comprimere più file in un unico archivio
`CreateEntry` aggiunge una nuova voce di file all'archivio. Puoi chiamarlo ripetutamente per raggruppare quanti file desideri.  

**Spiegazione**

- Il codice segue lo stesso schema del Passo 1, ma aggiunge una seconda voce (`lcet10.txt`).  
- Puoi ripetere `CreateEntry` quante volte necessario; la libreria mantiene automaticamente la struttura TAR interna.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Passo 3: specificare la directory dei documenti
Imposta `dataDir` su un percorso di cartella completamente qualificato, ad esempio `@"C:\MyFiles\"`. Mantenere la directory in una variabile rende il codice riutilizzabile e più facile da mantenere.

```csharp
string dataDir = "Your Document Directory";
```

## Come comprimere file tar.lz con Aspose.Zip per .NET?

Istanzia un `TarArchive`, aggiungi ogni file di origine con `CreateEntry`, quindi chiama `SaveLzipped`. L'API gestisce il buffering degli stream e la compressione LZMA, così ottieni un file compatto `*.tar.lz` senza scrivere file intermedi su disco.

## Come creare un archivio tar.lz usando Aspose.Zip per .NET?

Crea un oggetto `TarArchive`, alimentalo con i file desiderati tramite `CreateEntry` e infine invoca `SaveLzipped`. Il metodo scrive l'archivio compresso direttamente nella posizione di destinazione, supportando archivi fino a **2 GB** senza caricare l'intero contenuto in memoria.

## Problemi comuni e risoluzione

| Sintomo | Causa probabile | Soluzione |
|---------|-----------------|-----------|
| `FileNotFoundException` durante l'esecuzione del campione | `dataDir` punta a una cartella inesistente o il nome del file è scritto in modo errato | Verifica il percorso e i nomi dei file; usa `Path.Combine` per sicurezza. |
| Il file di output è **0 KB** | `archive.SaveLzipped` è stato chiamato prima di aggiungere voci | Assicurati che almeno una chiamata a `CreateEntry` preceda `SaveLzipped`. |
| La compressione sembra lenta | File di grandi dimensioni con la dimensione predefinita del buffer | Considera di elaborare i file a blocchi o di usare I/O asincrono se le prestazioni sono critiche. |

## Domande frequenti

**Q:** Posso comprimere file di qualsiasi dimensione usando Aspose.Zip per .NET?  
A: Sì, la libreria gestisce sia file piccoli che molto grandi; può elaborare archivi fino a **2 GB** senza caricare l'intero archivio in memoria.

**Q:** Il codice è compatibile con l'ultima versione di Aspose.Zip?  
A: Il campione è mirato alla versione corrente; mantieni sempre il pacchetto NuGet aggiornato per correzioni di bug e nuove funzionalità.

**Q:** Ci sono considerazioni sulla licenza?  
A: È necessaria una licenza commerciale per l'uso in produzione. Vedi i dettagli della licenza sul [sito Aspose](https://purchase.aspose.com/buy).

**Q:** Posso usarlo in un progetto commerciale?  
A: Assolutamente – una volta che possiedi una licenza valida, puoi incorporare la libreria in qualsiasi applicazione commerciale.

**Q:** Dove posso ottenere aiuto se incontro problemi?  
A: Visita il [forum Aspose.Zip](https://forum.aspose.com/c/zip/37) per supporto della community e assistenza ufficiale.

---

**Ultimo aggiornamento:** 2026-12-14  
**Testato con:** Aspose.Zip for .NET (latest release)  
**Autore:** Aspose  

---

## Tutorial correlati

- [Creare archivio tar e aggiungere file a tar con Aspose.Zip per .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Come comprimere tar e creare TarBz2 con Aspose.Zip per .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Aggiungere file a tar e creare archivio tarxz con Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}