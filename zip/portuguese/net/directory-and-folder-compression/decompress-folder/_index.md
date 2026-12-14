---
date: 2026-12-14
description: Como compactar pasta no .NET usando Aspose.Zip – aprenda a comprimir
  um diretório em zip e extrair o zip para um diretório com código passo a passo e
  as melhores práticas.
images:
- /net/directory-and-folder-compression/decompress-folder/og-image.png
keywords:
- compress directory to zip
- zip folder programmatically
- extract zip to directory
- extract zip archive .net
- how to zip folder
lastmod: 2026-12-14
linktitle: Descompactando uma Pasta
og_description: Aprenda como compactar pasta no .NET usando Aspose.Zip. Este guia
  mostra passo a passo como comprimir um diretório em um arquivo zip e extraí‑lo de
  volta para uma pasta, com código de boas práticas e dicas de desempenho.
og_image_alt: Screenshot of Aspose.Zip .NET code compressing and extracting a folder
og_title: Como compactar pasta – comprimir e descompactar com Aspose.Zip
schemas:
- author: Aspose
  dateModified: '2026-12-14'
  description: How to zip folder in .NET using Aspose.Zip – learn to compress directory
    to zip and extract zip to directory with step‑by‑step code and best practices.
  headline: How to zip folder – compress and extract with Aspose.Zip
  type: TechArticle
- description: How to zip folder in .NET using Aspose.Zip – learn to compress directory
    to zip and extract zip to directory with step‑by‑step code and best practices.
  name: How to zip folder – compress and extract with Aspose.Zip
  steps:
  - name: Zip folder programmatically
    text: 'The `CompressDirectory` class provides a static `Run` method that creates
      a zip archive from a folder. We’ll create a zip file from the directory you
      plan to decompress later. The `CompressDirectory.Run()` helper does the heavy
      lifting. > **Pro tip:** The `CompressDirectory` sample packs every file '
  - name: extract zip to directory – How to unzip folder in .NET
    text: '#### Step 2.1: Open the Zip File Open the generated archive with a `FileStream`.
      This prepares the file for reading.'
  - name: '2: Create Archive Instance'
    text: Instantiate the `Archive` object, which represents the zip container.
  - name: '3: extract zip archive .net'
    text: Finally, extract the contents to a new folder. This is the **extract zip
      to directory** step.
  type: HowTo
- questions:
  - answer: Yes, Aspose.Zip supports all file types—text, binary, images, PDFs, and
      more—because it treats files as byte streams without format restrictions.
    question: Can I use Aspose.Zip for .NET with any type of file?
  - answer: Absolutely. It processes multi‑gigabyte archives using less than 10 MB
      of RAM and can compress at speeds exceeding 150 MB/s on a typical server CPU.
    question: Is Aspose.Zip suitable for large‑scale applications?
  - answer: Explore the detailed docs [here](https://reference.aspose.com/zip/net/).
    question: Where can I find comprehensive documentation for Aspose.Zip for .NET?
  - answer: Yes, a free trial is available at the [Aspose.Zip download page](https://releases.aspose.com/).
    question: Can I try Aspose.Zip before purchasing?
  - answer: Visit the [Aspose.Zip forum](https://forum.aspose.com/c/zip/37) for community
      help and official assistance.
    question: How can I get support for Aspose.Zip for .NET?
  type: FAQPage
second_title: Aspose.Zip .NET API for Files Compression & Archiving
tags:
- zip folder
- Aspose.Zip
- .NET compression
- file archiving
title: Como Compactar Pasta – Comprimir Diretório com Aspose.Zip para .NET
url: /pt/net/directory-and-folder-compression/decompress-folder/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Como compactar pasta – comprimir diretório com Aspose.Zip para .NET

Se você está procurando uma solução clara, **compress directory to zip**, em uma aplicação .NET, chegou ao lugar certo. Neste tutorial, percorreremos todo o fluxo — primeiro vamos **compress directory to zip**, depois mostraremos os passos exatos para **extract zip to directory** (também conhecido como como descompactar pasta). Ao final, você terá um padrão reutilizável e programático para operações de zip de pastas que funciona em .NET Framework, .NET Core e .NET 5/6+.

## Respostas rápidas
O método `Archive.ExtractToDirectory` extrai todas as entradas de um arquivo zip para uma pasta especificada.

- **O que significa “compress directory to zip”?** Significa transformar o conteúdo de uma pasta em um único .zip file.  
- **Como faço para **extract zip to directory**?** Use o método `Archive.ExtractToDirectory` conforme mostrado no guia.  
- **Quais versões do .NET são suportadas?** Todas as versões modernas do .NET Framework, .NET Core e .NET 5/6+.  
- **É necessária uma licença para produção?** Sim, uma licença comercial do Aspose.Zip é necessária para uso que não seja de avaliação.  
- **Posso automatizar isso em pipelines CI/CD?** Absolutamente — basta adicionar o mesmo código aos seus scripts de build.

## O que é “how to zip folder”?
**How to zip folder** é o processo de pegar cada arquivo e subpasta dentro de um diretório e empacotá‑los em um único arquivo .zip compactado. Esta operação reduz o tamanho de armazenamento, acelera as transferências de rede e cria um pacote portátil que pode ser movido ou versionado como uma única entidade.

## Por que usar Aspose.Zip para .NET?
Aspose.Zip fornece uma API **pure‑managed** que não requer DLLs nativas, suporta **50+** formatos de entrada e saída, e pode lidar com arquivos maiores que 2 GB sem carregar o arquivo inteiro na memória. Também oferece proteção por senha integrada, tratamento de nomes de arquivos Unicode e streaming que mantém o uso de memória abaixo de 10 MB mesmo para arquivos de vários gigabytes, tornando‑a ideal para cenários de alto rendimento no lado do servidor.

## Pré‑requisitos
- **Aspose.Zip for .NET** library installed (biblioteca instalada (baixe a biblioteca Aspose.Zip .NET [aqui](https://releases.aspose.com/zip/net/))).  
- Uma pasta no disco que você deseja arquivar – defina seu caminho na variável `dataDir`.  
- Ambiente de desenvolvimento .NET (Visual Studio, VS Code ou qualquer IDE de sua preferência).  

## Import namespaces
Primeiro, traga os namespaces necessários para o escopo:

```csharp
using Aspose.Zip;
using System.IO;
```

## Comprimir diretório para zip – guia passo a passo

### Etapa 1: Compactar pasta programaticamente
`CompressDirectory` é uma classe auxiliar que cria um arquivo zip a partir de um caminho de pasta.  
A classe `CompressDirectory` fornece um método estático `Run` que cria um arquivo zip a partir de uma pasta.

Vamos criar um arquivo zip a partir do diretório que você planeja descompactar mais tarde. O auxiliar `CompressDirectory.Run()` faz o trabalho pesado.

```csharp
string dataDir = "Your Document Directory";
CompressDirectory.Run();
```

> **Dica:** O exemplo `CompressDirectory` empacota todos os arquivos em `dataDir` em `CompressDirectory_out.zip`. Sinta‑se à vontade para renomear o arquivo de saída conforme suas convenções de nomenclatura.

### Etapa 2: Extrair zip para diretório – como descompactar pasta em .NET

#### Etapa 2.1: Abrir o arquivo zip
Abra o arquivo gerado com um `FileStream`. Isso prepara o arquivo para leitura.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Open))
{
```

#### Etapa 2.2: Criar instância do arquivo
Instancie o objeto `Archive`, que representa o contêiner zip.

```csharp
    using (var archive = new Archive(zipFile))
    {
```

#### Etapa 2.3: Extrair arquivo zip .NET
Finalmente, extraia o conteúdo para uma nova pasta. Esta é a etapa de **extract zip to directory**.

```csharp
        archive.ExtractToDirectory(dataDir + "DecompressFolder_out");
    }
}
```

## Por que isso importa
Compactar e extrair pastas com a mesma biblioteca garante que o formato do arquivo permaneça consistente entre as operações. Usar o Aspose.Zip significa obter uma única API bem testada para ambas as partes do fluxo de trabalho, o que simplifica a manutenção e reduz a chance de incompatibilidades.

- **Consistência:** Usar a mesma biblioteca para compressão e extração garante formatos de arquivo compatíveis.  
- **Desempenho:** Aspose.Zip transmite dados de forma eficiente, de modo que até arquivos de vários gigabytes são manipulados com baixo consumo de memória.  
- **Segurança:** O suporte integrado à proteção por senha permite que você proteja o arquivo zip sem código adicional.

## Casos de uso comuns
- **Backups automatizados** – compacte uma pasta de logs todas as noites e armazene‑a em armazenamento na nuvem.  
- **Pacotes de implantação** – agrupe ativos web estáticos antes de publicar em um servidor.  
- **Troca de dados** – envie uma coleção de arquivos entre serviços como um único arquivo.

## Problemas comuns & soluções

| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| `UnauthorizedAccessException` when extracting | A pasta de destino está somente leitura ou em uso | Certifique‑se de que o caminho de destino seja gravável e não esteja bloqueado |
| Empty output folder after extraction | Caminho do zip de origem errado | Verifique novamente se `dataDir + "CompressDirectory_out.zip"` aponta para o arquivo correto |
| Large files cause OutOfMemoryException | Uso do tamanho de buffer padrão em arquivos muito grandes | Use `ArchiveOptions` para aumentar o tamanho do buffer ou transmita os arquivos em blocos |

## Perguntas frequentes

**Q: Posso usar Aspose.Zip para .NET com qualquer tipo de arquivo?**  
A: Sim, o Aspose.Zip suporta todos os tipos de arquivo — texto, binário, imagens, PDFs e mais — porque trata os arquivos como fluxos de bytes sem restrições de formato.

**Q: O Aspose.Zip é adequado para aplicações de grande escala?**  
A: Absolutamente. Ele processa arquivos de vários gigabytes usando menos de 10 MB de RAM e pode compactar a velocidades superiores a 150 MB/s em uma CPU de servidor típica.

**Q: Onde posso encontrar documentação abrangente para Aspose.Zip para .NET?**  
A: Explore a documentação detalhada do Aspose.Zip .NET [aqui](https://reference.aspose.com/zip/net/).

**Q: Posso experimentar o Aspose.Zip antes de comprar?**  
A: Sim, um teste gratuito está disponível na [página de download do Aspose.Zip](https://releases.aspose.com/).

**Q: Como posso obter suporte para Aspose.Zip para .NET?**  
A: Visite o [fórum do Aspose.Zip](https://forum.aspose.com/c/zip/37) para ajuda da comunidade e assistência oficial.

**Última atualização:** 2026-12-14  
**Testado com:** Aspose.Zip 24.11 for .NET  
**Autor:** Aspose  

## Tutoriais relacionados

- [Como adicionar pasta ao zip usando Aspose.Zip para .NET – Compactar arquivos com FileInfo](/zip/net/file-compression/compress-files-fileinfo/)
- [compactar múltiplos arquivos c# – Compactação sem esforço com Aspose.Zip para .NET](/zip/net/file-compression/compress-multiple-files/)
- [Como extrair zip para pasta com Aspose.Zip para .NET](/zip/net/file-decompression/decompress-compressed-folder-directory/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}