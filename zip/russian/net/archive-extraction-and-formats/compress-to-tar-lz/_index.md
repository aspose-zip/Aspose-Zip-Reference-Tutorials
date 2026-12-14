---
date: 2026-12-14
description: Узнайте, как добавить файлы в tar‑архив и создать файл tar.lz с помощью
  Aspose.Zip for .NET API, рассматривая сценарии с одним и несколькими файлами на
  понятных примерах.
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
linktitle: Сжатие в TarLz
og_description: Узнайте, как добавить файлы в tar‑архив и создать tar.lz‑архив с помощью
  Aspose.Zip for .NET. Руководство демонстрирует примеры с одним и несколькими файлами,
  необходимые условия и советы по устранению неполадок.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Добавление файлов в tar‑архив с помощью Aspose.Zip for .NET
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
title: Добавление файлов в tar‑архив с помощью Aspose.Zip for .NET
url: /ru/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Добавление файлов в tar‑архив с помощью Aspose.Zip для .NET

В современном .NET‑разработке часто требуется **добавлять файлы в tar‑архив** и сжимать его, чтобы уменьшить размер развертывания и время передачи по сети. Будь то резервное копирование, упаковка ресурсов для загрузки в облако или создание дистрибутивного пакета, tar.lz‑архив сочетает в себе простое группирование файлов и высокоэффективное LZ‑сжатие. Этот учебник пошагово покажет чистую, готовую к продакшну реализацию с использованием Aspose.Zip для .NET.

## Быстрые ответы
- **Какую библиотеку использовать?** Aspose.Zip для .NET.  
- **Сколько времени займет реализация?** Около 5‑10 минут для базового примера.  
- **Нужна ли лицензия?** Бесплатная пробная версия подходит для тестирования; для продакшна требуется коммерческая лицензия.  
- **Какие версии .NET поддерживаются?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Можно ли сжимать несколько файлов одновременно?** Да — просто добавьте больше записей перед сохранением.

## Как добавить файлы в tar‑архив с помощью Aspose.Zip для .NET?

Загрузите исходные файлы, создайте экземпляр `TarArchive`, добавьте каждый файл через `CreateEntry` и завершите вызовом `SaveLzipped`. Класс `TarArchive` представляет контейнер TAR, способный хранить несколько файлов. Метод `CreateEntry` добавляет файл в архив. Библиотека формирует структуру TAR и применяет LZMA‑сжатие внутри, выдавая единый файл `*.tar.lz` всего в несколько строк кода. Это стабильно работает на Windows, Linux и macOS без каких‑либо нативных зависимостей.

## Что такое сжатие tar.lz?

`tar.lz` — это TAR‑архив, сжатый алгоритмом LZMA (часто называют просто **LZ**). Он объединяет простоту группировки файлов TAR с высоким коэффициентом сжатия LZ, что делает его идеальным для резервных копий, распространения пакетов или любых сценариев, где важна пропускная способность.

## Почему стоит использовать Aspose.Zip для .NET?

Aspose.Zip предоставляет полностью управляемое, кроссплатформенное решение, которое создает TAR, ZIP и LZ‑архивы без внешних инструментов, поддерживает **35+ форматов архивов** и обеспечивает до **30 % лучшего сжатия** на больших файлах. Библиотека также предлагает детализированные исключения для надёжной обработки ошибок, плавно интегрируется с .NET‑логгерами и предоставляет события прогресса для длительных операций.

## Предварительные требования
- **Библиотека Aspose.Zip для .NET** — скачайте её со [страницы загрузки Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Папка, содержащая файлы, которые нужно архивировать. Путь к этой папке будет храниться в переменной `dataDir` (установите её в Шаге 3).

## Импорт пространств имён
Добавьте необходимые пространства имён, чтобы компилятор знал, где искать используемые классы.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Как создать tar.lz‑архив — пошаговое руководство

### Шаг 1: сжатие одного файла
Класс `TarArchive` — главный объект Aspose.Zip, представляющий один TAR‑файл в памяти.  

**Объяснение**

- `new TarArchive()` создаёт пустой TAR‑контейнер.  
- `CreateEntry` добавляет файл `alice29.txt` из вашего `dataDir`.  
- `SaveLzipped` записывает архив на диск и применяет LZ‑сжатие, получая `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Шаг 2: сжатие нескольких файлов в одном архиве
`CreateEntry` добавляет новую запись файла в архив. Вы можете вызывать его многократно, чтобы упаковать столько файлов, сколько требуется.  

**Объяснение**

- Код следует той же схеме, что и в Шаге 1, но добавляет вторую запись (`lcet10.txt`).  
- Вы можете повторять `CreateEntry` сколько угодно раз; библиотека автоматически поддерживает внутреннюю структуру TAR.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Шаг 3: указание каталога документов
Установите `dataDir` в полностью квалифицированный путь к папке, например, `@"C:\MyFiles\"`. Хранение пути в переменной делает код переиспользуемым и упрощает обслуживание.

```csharp
string dataDir = "Your Document Directory";
```

## Как сжимать tar.lz‑файлы с помощью Aspose.Zip для .NET?

Создайте `TarArchive`, добавьте каждый исходный файл через `CreateEntry`, затем вызовите `SaveLzipped`. API управляет буферизацией потоков и LZMA‑сжатием, поэтому вы получаете компактный `*.tar.lz` без записи промежуточных файлов на диск.

## Как создать tar.lz‑архив используя Aspose.Zip для .NET?

Создайте объект `TarArchive`, передайте ему нужные файлы через `CreateEntry` и в конце вызовите `SaveLzipped`. Метод записывает сжатый архив непосредственно в целевое место, поддерживая архивы до **2 GB** без загрузки всего содержимого в память.

## Распространённые ошибки и их устранение
| Симптом | Возможная причина | Решение |
|---------|-------------------|--------|
| `FileNotFoundException` при запуске примера | `dataDir` указывает на несуществующую папку или имя файла написано с ошибкой | Проверьте путь и имена файлов; используйте `Path.Combine` для надёжности. |
| Выходной файл **0 KB** | `archive.SaveLzipped` был вызван до добавления записей | Убедитесь, что хотя бы один вызов `CreateEntry` предшествует `SaveLzipped`. |
| Сжатие кажется медленным | Большие файлы при размере буфера по умолчанию | Рассмотрите обработку файлов кусками или асинхронный ввод‑вывод, если требуется высокая производительность. |

## Часто задаваемые вопросы

**В:** Можно ли сжимать файлы любого размера с помощью Aspose.Zip для .NET?  
**О:** Да, библиотека работает как с небольшими, так и с очень большими файлами; она может обрабатывать архивы до **2 GB** без загрузки всего архива в память.

**В:** Совместим ли код с последним релизом Aspose.Zip?  
**О:** Пример ориентирован на текущую версию; всегда поддерживайте пакет NuGet в актуальном состоянии для получения исправлений и новых возможностей.

**В:** Есть ли лицензионные нюансы?  
**О:** Для продакшна требуется коммерческая лицензия. Смотрите детали лицензирования на [сайте Aspose](https://purchase.aspose.com/buy).

**В:** Можно ли использовать это в коммерческом проекте?  
**О:** Абсолютно — после получения действующей лицензии библиотеку можно внедрять в любое коммерческое приложение.

**В:** Где получить помощь при возникновении проблем?  
**О:** Посетите [форум Aspose.Zip](https://forum.aspose.com/c/zip/37) для поддержки сообщества и официальной помощи.

---

**Последнее обновление:** 2026-12-14  
**Тестировано с:** Aspose.Zip для .NET (последний релиз)  
**Автор:** Aspose  

---



## Связанные учебники

- [Create tar archive and add files to tar with Aspose.Zip for .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [How to compress tar and create TarBz2 with Aspose.Zip for .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Add files to tar and create tarxz archive with Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}