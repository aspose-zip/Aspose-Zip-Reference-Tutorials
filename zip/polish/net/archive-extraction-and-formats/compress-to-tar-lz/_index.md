---
date: 2026-12-14
description: Dowiedz się, jak dodać pliki do archiwum tar i utworzyć plik tar.lz przy
  użyciu API Aspose.Zip for .NET, obejmując scenariusze pojedynczych i wielu plików
  z przejrzystymi przykładami.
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
linktitle: Kompresja do TarLz
og_description: Dowiedz się, jak dodać pliki do archiwum tar i wygenerować archiwum
  tar.lz przy użyciu Aspose.Zip for .NET. Poradnik pokazuje przykłady pojedynczych
  i wielu plików, wymagania wstępne oraz wskazówki rozwiązywania problemów.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Dodaj pliki do archiwum tar przy użyciu Aspose.Zip for .NET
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
title: Dodaj pliki do archiwum tar przy użyciu Aspose.Zip for .NET
url: /pl/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Dodaj pliki do archiwum tar przy użyciu Aspose.Zip dla .NET

W nowoczesnym rozwoju .NET często trzeba **dodawać pliki do archiwum tar** i kompresować je, aby zmniejszyć rozmiar wdrożenia oraz czas transferu sieciowego. Niezależnie od tego, czy przygotowujesz kopię zapasową, pakujesz zasoby do przesłania w chmurze, czy tworzysz pakiet dystrybucyjny, archiwum tar.lz zapewnia najlepsze z obu światów: prostą grupowanie plików oraz wysoką kompresję LZ. Ten samouczek przeprowadzi Cię przez czystą, gotową do produkcji implementację przy użyciu Aspose.Zip dla .NET.

## Szybkie odpowiedzi
- **Jakiej biblioteki powinienem używać?** Aspose.Zip for .NET.  
- **Jak długo trwa implementacja?** Około 5‑10 minut dla podstawowego przykładu.  
- **Czy potrzebna jest licencja?** Darmowa wersja próbna działa do testów; licencja komercyjna jest wymagana w produkcji.  
- **Jakie wersje .NET są obsługiwane?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Czy mogę kompresować wiele plików jednocześnie?** Tak – po prostu dodaj więcej wpisów przed zapisaniem.

## Jak dodać pliki do archiwum tar przy użyciu Aspose.Zip dla .NET?

Wczytaj pliki źródłowe, utwórz instancję `TarArchive`, dodaj każdy plik za pomocą `CreateEntry`, a na koniec wywołaj `SaveLzipped`. Klasa `TarArchive` reprezentuje kontener TAR, który może przechowywać wiele plików. Metoda `CreateEntry` dodaje wpis pliku do archiwum. Biblioteka buduje strukturę TAR i wewnętrznie stosuje kompresję LZMA, dostarczając pojedynczy plik `*.tar.lz` w zaledwie kilku linijkach kodu. Działa to spójnie na Windows, Linux i macOS bez żadnych natywnych zależności.

## Czym jest kompresja tar.lz?

`tar.lz` to archiwum TAR, które zostało skompresowane przy użyciu algorytmu LZMA (często określanego po prostu jako **LZ**). Łączy prostotę grupowania plików TAR z wysokim współczynnikiem kompresji LZ, co czyni je idealnym do plików kopii zapasowych, dystrybucji pakietów lub wszelkich scenariuszy, w których liczy się przepustowość.

## Dlaczego używać Aspose.Zip dla .NET?

Aspose.Zip zapewnia czysto zarządzane, wieloplatformowe rozwiązanie, które tworzy archiwa TAR, ZIP i oparte na LZ bez zewnętrznych narzędzi, obsługuje **ponad 35 formatów archiwów**, i oferuje do **30 % lepszej kompresji** przy dużych plikach. Biblioteka oferuje także szczegółowe wyjątki dla solidnego obsługi błędów, integruje się płynnie z frameworkami logowania .NET oraz dostarcza zdarzenia postępu dla długotrwałych operacji.

## Wymagania wstępne
- **Biblioteka Aspose.Zip for .NET** – pobierz ją ze [strony pobierania Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Folder zawierający pliki, które chcesz zarchiwizować. Ścieżka do tego folderu zostanie zapisana w zmiennej `dataDir` (ustawisz ją w Kroku 3).

## Importuj przestrzenie nazw
Dodaj wymagane przestrzenie nazw, aby kompilator wiedział, gdzie znaleźć klasy, których będziemy używać.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Jak utworzyć archiwum tar.lz – przewodnik krok po kroku

### Krok 1: kompresja pojedynczego pliku
Klasa `TarArchive` jest obiektem najwyższego poziomu w Aspose.Zip, który reprezentuje pojedynczy plik TAR w pamięci.  

**Wyjaśnienie**

- `new TarArchive()` tworzy pusty kontener TAR.  
- `CreateEntry` dodaje plik `alice29.txt` z Twojego `dataDir`.  
- `SaveLzipped` zapisuje archiwum na dysku i stosuje kompresję LZ, tworząc `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Krok 2: kompresja wielu plików w jednym archiwum
`CreateEntry` dodaje nowy wpis pliku do archiwum. Możesz wywoływać go wielokrotnie, aby spakować dowolną liczbę plików.  

**Wyjaśnienie**

- Kod podąża tym samym schematem co Krok 1, ale dodaje drugi wpis (`lcet10.txt`).  
- Możesz powtarzać `CreateEntry` dowolną liczbę razy; biblioteka automatycznie utrzymuje wewnętrzną strukturę TAR.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Krok 3: określ katalog dokumentów
Ustaw `dataDir` na pełną ścieżkę folderu, np. `@"C:\MyFiles\"`. Przechowywanie katalogu w zmiennej sprawia, że kod jest wielokrotnego użytku i łatwiejszy w utrzymaniu.

```csharp
string dataDir = "Your Document Directory";
```

## Jak kompresować pliki tar.lz przy użyciu Aspose.Zip dla .NET?

Utwórz instancję `TarArchive`, dodaj każdy plik źródłowy za pomocą `CreateEntry`, a następnie wywołaj `SaveLzipped`. API obsługuje buforowanie strumieni i kompresję LZMA, dzięki czemu otrzymujesz kompaktowy plik `*.tar.lz` bez zapisywania plików pośrednich na dysku.

## Jak utworzyć archiwum tar.lz przy użyciu Aspose.Zip dla .NET?

Utwórz obiekt `TarArchive`, podaj mu żądane pliki za pomocą `CreateEntry`, a na końcu wywołaj `SaveLzipped`. Metoda zapisuje skompresowane archiwum bezpośrednio w docelowej lokalizacji, obsługując archiwa do **2 GB** bez ładowania całej zawartości do pamięci.

## Typowe pułapki i rozwiązywanie problemów

| Objaw | Prawdopodobna przyczyna | Rozwiązanie |
|---------|--------------|-----|
| `FileNotFoundException` podczas uruchamiania przykładu | `dataDir` wskazuje na nieistniejący folder lub nazwa pliku jest błędna | Zweryfikuj ścieżkę i nazwy plików; użyj `Path.Combine` dla bezpieczeństwa. |
| Plik wyjściowy ma **0 KB** | `archive.SaveLzipped` został wywołany przed dodaniem jakichkolwiek wpisów | Upewnij się, że przynajmniej jedno wywołanie `CreateEntry` poprzedza `SaveLzipped`. |
| Kompresja wydaje się wolna | Duże pliki przy domyślnym rozmiarze bufora | Rozważ przetwarzanie plików w fragmentach lub użycie asynchronicznego I/O, jeśli wydajność jest krytyczna. |

## Najczęściej zadawane pytania

**Q:** Czy mogę kompresować pliki dowolnego rozmiaru przy użyciu Aspose.Zip dla .NET?  
A: Tak, biblioteka obsługuje zarówno małe, jak i bardzo duże pliki; może przetwarzać archiwa do **2 GB** bez ładowania całego archiwum do pamięci.

**Q:** Czy kod jest kompatybilny z najnowszą wersją Aspose.Zip?  
A: Przykład jest skierowany do bieżącej wersji; zawsze utrzymuj pakiet NuGet w najnowszej wersji, aby uzyskać poprawki błędów i nowe funkcje.

**Q:** Czy istnieją kwestie licencyjne?  
A: Licencja komercyjna jest wymagana do użytku produkcyjnego. Zobacz szczegóły licencjonowania na [stronie Aspose](https://purchase.aspose.com/buy).

**Q:** Czy mogę używać tego w projekcie komercyjnym?  
A: Oczywiście – po uzyskaniu ważnej licencji możesz osadzić bibliotekę w dowolnej aplikacji komercyjnej.

**Q:** Gdzie mogę uzyskać pomoc, jeśli napotkam problemy?  
A: Odwiedź [forum Aspose.Zip](https://forum.aspose.com/c/zip/37) w celu uzyskania wsparcia społeczności i pomocy oficjalnej.

---

**Last Updated:** 2026-12-14  
**Testowano z:** Aspose.Zip for .NET (najnowsze wydanie)  
**Autor:** Aspose  

---

## Powiązane samouczki

- [Utwórz archiwum tar i dodaj pliki do tar przy użyciu Aspose.Zip dla .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Jak skompresować tar i utworzyć TarBz2 przy użyciu Aspose.Zip dla .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Dodaj pliki do tar i utwórz archiwum tarxz przy użyciu Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}