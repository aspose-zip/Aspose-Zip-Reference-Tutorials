---
date: 2026-12-14
description: Aprenda cómo agregar archivos a un archivo tar y crear un archivo tar.lz
  usando la API Aspose.Zip for .NET, cubriendo escenarios de un solo archivo y varios
  archivos con ejemplos claros.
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
linktitle: Compresión a TarLz
og_description: Aprenda cómo agregar archivos a un archivo tar y generar un archivo
  tar.lz usando Aspose.Zip for .NET. La guía muestra ejemplos de un solo archivo y
  varios archivos, requisitos previos y consejos de solución de problemas.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Agregar archivos a un archivo tar con Aspose.Zip for .NET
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
title: Agregar archivos a un archivo tar con Aspose.Zip for .NET
url: /es/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Agregar archivos a un archivo tar con Aspose.Zip para .NET

En el desarrollo moderno de .NET, a menudo necesitas **agregar archivos a un archivo tar** y comprimirlo para reducir el tamaño de despliegue y los tiempos de transferencia de red. Ya sea que estés preparando una copia de seguridad, agrupando recursos para una carga en la nube o creando un paquete de distribución, un archivo tar.lz te brinda lo mejor de ambos mundos: agrupación simple de archivos más compresión LZ de alta relación. Este tutorial te guía paso a paso con una implementación limpia y lista para producción usando Aspose.Zip para .NET.

## Respuestas rápidas
- **¿Qué biblioteca debo usar?** Aspose.Zip para .NET.  
- **¿Cuánto tiempo lleva la implementación?** Aproximadamente 5‑10 minutos para un ejemplo básico.  
- **¿Necesito una licencia?** Una prueba gratuita funciona para pruebas; se requiere una licencia comercial para producción.  
- **¿Qué versiones de .NET son compatibles?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **¿Puedo comprimir varios archivos a la vez?** Sí, solo agrega más entradas antes de guardar.

## ¿Cómo agregar archivos a un archivo tar usando Aspose.Zip para .NET?

Carga tus archivos fuente, crea una instancia de `TarArchive`, agrega cada archivo con `CreateEntry` y finaliza llamando a `SaveLzipped`. La clase `TarArchive` representa un contenedor TAR que puede contener varios archivos. El método `CreateEntry` agrega una entrada de archivo al archivo. La biblioteca construye la estructura TAR y aplica compresión LZMA internamente, generando un único archivo `*.tar.lz` en solo unas pocas líneas de código. Esto funciona de manera consistente en Windows, Linux y macOS sin dependencias nativas.

## ¿Qué es la compresión tar.lz?

`tar.lz` es un archivo TAR que ha sido comprimido usando el algoritmo LZMA (a menudo referido simplemente como **LZ**). Combina la simplicidad del agrupamiento de archivos de TAR con la alta relación de compresión de LZ, lo que lo hace ideal para archivos de copia de seguridad, distribución de paquetes o cualquier escenario donde el ancho de banda sea importante.

## ¿Por qué usar Aspose.Zip para .NET?

Aspose.Zip ofrece una solución totalmente administrada, multiplataforma, que crea archivos TAR, ZIP y basados en LZ sin herramientas externas, soporta **más de 35 formatos de archivo**, y brinda hasta **un 30 % mejor compresión** en archivos grandes. La biblioteca también proporciona excepciones detalladas para un manejo robusto de errores, se integra sin problemas con los marcos de registro de .NET y suministra eventos de progreso para operaciones de larga duración.

## Requisitos previos
- Biblioteca **Aspose.Zip para .NET** – descárgala desde la [página de descarga de Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Una carpeta que contenga los archivos que deseas archivar. La ruta a esta carpeta se almacenará en la variable `dataDir` (la establecerás en el Paso 3).

## Importar espacios de nombres
Agrega los espacios de nombres requeridos para que el compilador sepa dónde encontrar las clases que utilizaremos.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Cómo crear un archivo tar.lz – guía paso a paso

### Paso 1: comprimir un solo archivo
La clase `TarArchive` es el objeto de nivel superior de Aspose.Zip que representa un único archivo TAR en memoria.  

**Explicación**

- `new TarArchive()` crea un contenedor TAR vacío.  
- `CreateEntry` agrega el archivo `alice29.txt` desde tu `dataDir`.  
- `SaveLzipped` escribe el archivo en disco y aplica compresión LZ, produciendo `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Paso 2: comprimir varios archivos en un solo archivo
`CreateEntry` agrega una nueva entrada de archivo al archivo. Puedes llamarlo repetidamente para agrupar tantos archivos como necesites.  

**Explicación**

- El código sigue el mismo patrón que el Paso 1, pero agrega una segunda entrada (`lcet10.txt`).  
- Puedes repetir `CreateEntry` tantas veces como sea necesario; la biblioteca mantiene automáticamente la estructura interna TAR.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Paso 3: especificar tu directorio de documentos
Establece `dataDir` a una ruta de carpeta totalmente calificada, por ejemplo, `@"C:\MyFiles\"`. Mantener el directorio en una variable hace que el código sea reutilizable y más fácil de mantener.

```csharp
string dataDir = "Your Document Directory";
```

## ¿Cómo comprimir archivos tar.lz con Aspose.Zip para .NET?

Instancia un `TarArchive`, agrega cada archivo fuente con `CreateEntry` y luego llama a `SaveLzipped`. La API maneja el almacenamiento en búfer de streams y la compresión LZMA, de modo que obtienes un archivo `*.tar.lz` compacto sin escribir archivos intermedios en disco.

## ¿Cómo crear un archivo tar.lz usando Aspose.Zip para .NET?

Crea un objeto `TarArchive`, aliméntalo con los archivos deseados mediante `CreateEntry` y finalmente invoca `SaveLzipped`. El método escribe el archivo comprimido directamente en la ubicación de destino, soportando archivos de hasta **2 GB** sin cargar todo el contenido en memoria.

## Problemas comunes y solución de errores
| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| `FileNotFoundException` al ejecutar el ejemplo | `dataDir` apunta a una carpeta inexistente o el nombre del archivo está mal escrito | Verifica la ruta y los nombres de archivo; usa `Path.Combine` por seguridad. |
| El archivo de salida es **0 KB** | `archive.SaveLzipped` se llamó antes de agregar entradas | Asegúrate de que al menos una llamada a `CreateEntry` preceda a `SaveLzipped`. |
| La compresión parece lenta | Archivos grandes con el tamaño de búfer predeterminado | Considera procesar los archivos en fragmentos o usar I/O asíncrono si el rendimiento es crítico. |

## Preguntas frecuentes

**P:** ¿Puedo comprimir archivos de cualquier tamaño con Aspose.Zip para .NET?  
**R:** Sí, la biblioteca maneja tanto archivos pequeños como muy grandes; puede procesar archivos de hasta **2 GB** sin cargar todo el archivo en memoria.

**P:** ¿El código es compatible con la última versión de Aspose.Zip?  
**R:** El ejemplo está dirigido a la versión actual; mantén siempre el paquete NuGet actualizado para obtener correcciones de errores y nuevas funciones.

**P:** ¿Hay consideraciones de licenciamiento?  
**R:** Se requiere una licencia comercial para uso en producción. Consulta los detalles de licenciamiento en el [sitio web de Aspose](https://purchase.aspose.com/buy).

**P:** ¿Puedo usar esto en un proyecto comercial?  
**R:** Absolutamente, una vez que tengas una licencia válida, puedes integrar la biblioteca en cualquier aplicación comercial.

**P:** ¿Dónde puedo obtener ayuda si encuentro problemas?  
**R:** Visita el [foro de Aspose.Zip](https://forum.aspose.com/c/zip/37) para soporte comunitario y asistencia oficial.

---

**Última actualización:** 2026-12-14  
**Probado con:** Aspose.Zip para .NET (última versión)  
**Autor:** Aspose  

---



## Tutoriales relacionados

- [Crear archivo tar y agregar archivos a tar con Aspose.Zip para .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Cómo comprimir tar y crear TarBz2 con Aspose.Zip para .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Agregar archivos a tar y crear archivo tarxz con Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}