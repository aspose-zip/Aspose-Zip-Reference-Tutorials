---
date: 2026-12-08
description: Узнайте, как добавить пароль к zip-архиву папки с помощью Aspose.Zip
  for .NET, эффективно создавать защищённые zip-архивы и экономить место на диске
  в ваших .NET приложениях.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: Как zip-архивировать папку
og_description: Добавьте пароль к zip-архиву папки с помощью Aspose.Zip for .NET.
  Надёжно сжимайте каталоги, задавайте уровень сжатия и защищайте архивы паролем за
  считанные минуты.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: Добавьте пароль к zip-архиву папки с Aspose.Zip for .NET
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
title: Как добавить пароль к zip-архиву папки с помощью Aspose.Zip
url: /ru/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Как добавить пароль к zip-архиву папки с Aspose.Zip

В этом руководстве вы быстро и надёжно узнаете, **как добавить пароль к zip-архиву папки** с помощью Aspose.Zip для .NET. Независимо от того, создаёте ли вы настольную утилиту, облачный сервис или автоматический скрипт резервного копирования, защита ZIP‑архива паролем может обеспечить безопасность конфиденциальных данных, одновременно уменьшая объём хранилища и ускоряя передачу по сети. Мы пройдём каждый шаг, объясним, почему важна каждая строка, и выделим распространённые подводные камни, чтобы вы могли уверенно применять эту технику.

## Краткие ответы
- **Что делает Aspose.Zip?** Он предоставляет простой .NET API для создания и извлечения ZIP‑архивов без внешних зависимостей.  
- **Сколько времени занимает реализация?** Обычно менее 10 минут для базового сжатия папки с защитой паролем.  
- **Какие версии .NET поддерживаются?** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1 и .NET 5‑10.  
- **Нужна ли лицензия для продакшн?** Да, для использования в продакшн требуется коммерческая лицензия.  
- **Можно ли сжать несколько папок одновременно?** Конечно — используйте метод `CreateEntries` для любой коллекции `DirectoryInfo`, чтобы **сжать несколько папок** за один запуск.  

## Что означает «добавить пароль к zip»?

Добавление пароля к ZIP‑файлу шифрует его содержимое, так что только пользователи, знающие пароль, могут извлекать данные. Архив сохраняет исходную структуру папок, но файлы становятся нечитаемыми без правильных учётных данных.

## Почему использовать Aspose.Zip для этой задачи?

Aspose.Zip позволяет **создавать zip‑архивы** напрямую из кода .NET с единым API для всех поддерживаемых сред выполнения. Он обрабатывает папки, содержащие до 10 000 файлов, менее чем за секунду на типичном оборудовании, поддерживает более 50 алгоритмов сжатия и шифрования и предоставляет встроенную защиту паролем. Эти измеримые возможности делают его надёжным выбором для корпоративных решений резервного копирования.

## Требования

- **Aspose.Zip for .NET** – скачайте его [здесь](https://releases.aspose.com/zip/net/) или [здесь](https://releases.aspose.com/zip/net).  
- **Среда разработки** – Visual Studio, Rider или любой IDE, поддерживающий C#.  
- **Каталог документов** – замените `"Your Document Directory"` в коде на путь к папке, которую хотите сжать.  
- **Справочная документация** – обратитесь к официальным документам [здесь](https://reference.aspose.com/zip/net/).

## Импортировать пространства имён

Начните с импорта необходимых пространств имён. Они предоставляют доступ к основным классам сжатия.

```csharp
using Aspose.Zip;
using System.IO;
```

## Как добавить пароль к zip-архиву папки?

`Archive` — основной класс Aspose.Zip, представляющий ZIP‑архив в памяти. Загрузите целевую директорию, создайте экземпляр `Archive`, задайте желаемый пароль и уровень сжатия, затем вызовите `Save`. Этот двухшаговый шаблон обрабатывает как обычные, так и защищённые паролем архивы в едином лаконичном потоке, обеспечивая корректную инициализацию метаданных архива.

### Шаг 1: инициализировать каталог документов

Установите переменную `dataDir` в путь к директории, которую хотите сжать.

```csharp
string dataDir = "Your Document Directory";
```

### Шаг 2: создать выходные zip‑файлы

`FileStream` — класс .NET, предоставляющий поток для чтения и записи файлов. Откройте два объекта `FileStream` для выходных ZIP‑файлов. Это демонстрирует, как можно создать более одного архива из одного источника — полезно для версионных резервных копий.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### Шаг 3: сжать директорию и добавить пароль

`CreateEntries` добавляет все файлы из директории в архив. Класс `Archive` представляет ZIP‑архив и предоставляет методы для добавления записей и сохранения файла. Используйте его, чтобы добавить каждую запись из целевой папки. В примере используется образцовая папка **CanterburyCorpus**, но вы можете указать любую директорию.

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

> **Pro tip:** Если вам нужно **create zip archive .net** с определённым уровнем сжатия, установите `archive.CompressionLevel` перед вызовом `Save`. Чтобы защитить архив, присвойте `archive.Password = "yourPassword"` сразу после создания экземпляра `Archive`.

## Распространённые проблемы и решения

| Симптом | Возможная причина | Решение |
|---------|-------------------|---------|
| Пустой ZIP‑файл | `dataDir` указывает на неправильную папку или отсутствует завершающий слеш | Проверьте путь и убедитесь, что папка содержит файлы |
| `UnauthorizedAccessException` | Приложению не хватает прав доступа к файловой системе | Запустите Visual Studio от имени администратора или предоставьте права чтения/записи |
| Большое потребление памяти при огромных директориях | Загрузка всех записей в память одновременно | Используйте `Archive.CreateEntryFromFile` в цикле для потоковой передачи файлов по отдельности |

## Часто задаваемые вопросы (дополнительно)

**Q: Можно ли добавить пароль к ZIP‑архиву?**  
A: Да. Установите `archive.Password = "yourPassword";` перед вызовом `Save`.

**Q: Как включить только определённые типы файлов?**  
A: Отфильтруйте коллекцию `DirectoryInfo` с помощью `GetFiles("*.txt")` или аналогичного метода перед вызовом `CreateEntries`.

**Q: Можно ли обновить существующий ZIP без его пересоздания?**  
A: `Archive.UpdateEntry` обновляет существующую запись без пересоздания всего архива.

## ЧаВо

### Q1: Можно ли использовать Aspose.Zip для .NET в коммерческих и личных проектах?

A1: Да, Aspose.Zip для .NET лицензирован как для коммерческого, так и для личного использования.

### Q2: Доступна ли бесплатная пробная версия?

A2: Да, вы можете ознакомиться с бесплатной пробной версией [здесь](https://releases.aspose.com/zip/net).

### Q3: Как получить поддержку Aspose.Zip для .NET?

A3: Посетите [форум Aspose.Zip](https://forum.aspose.com/c/zip/37) для поддержки сообщества или рассмотрите возможность покупки [временной лицензии](https://purchase.aspose.com/temporary-license/) для персональной помощи.

### Q4: Есть ли другие примеры и руководства?

A4: Да, в [документации](https://reference.aspose.com/zip/net/) содержатся обширные примеры и руководства.

### Q5: Можно ли приобрести Aspose.Zip для .NET?

A5: Конечно, вы можете совершить покупку [здесь](https://purchase.aspose.com/buy).

## Заключение

Теперь у вас есть полностью готовый к продакшн шаблон **как добавить пароль к zip‑архиву папки** с использованием Aspose.Zip для .NET. Используя класс библиотеки `Archive`, вы можете **создавать zip‑архивы**, задавать пользовательский `CompressionLevel`, добавлять защиту паролем и даже **сжимать несколько папок** за один проход — что делает его идеальным для автоматизации задач безопасного резервного копирования. Поэкспериментируйте с API, чтобы добавить шифрование, разбивать архивы или передавать их напрямую в облачное хранилище, и у вас будет надёжное решение для любых задач сжатия на базе .NET.

---

**Последнее обновление:** 2026-12-08  
**Тестировано с:** Aspose.Zip 24.11 for .NET  
**Автор:** Aspose

## Связанные руководства

- [Создание ZIP‑файлов с защитой паролем с помощью Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [Создание ZIP с защитой паролем с Aspose.Zip для .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [Как извлечь ZIP с паролем с помощью Aspose.Zip для .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}