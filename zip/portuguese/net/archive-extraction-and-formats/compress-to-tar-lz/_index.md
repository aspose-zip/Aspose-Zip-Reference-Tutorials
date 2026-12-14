---
date: 2026-12-14
description: Aprenda como adicionar arquivos a um arquivo tar e criar um arquivo tar.lz
  usando a API Aspose.Zip for .NET, abordando cenários de single‑file e multi‑file
  com exemplos claros.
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
linktitle: Compactando para TarLz
og_description: Aprenda como adicionar arquivos a um arquivo tar e gerar um arquivo
  tar.lz usando Aspose.Zip for .NET. O guia mostra exemplos de single‑file e multi‑file,
  pré-requisitos e dicas de solução de problemas.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Adicionar arquivos a um arquivo tar com Aspose.Zip for .NET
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
title: Adicionar arquivos a um arquivo tar com Aspose.Zip for .NET
url: /pt/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Adicionar arquivos a um arquivo tar com Aspose.Zip para .NET

Em desenvolvimento .NET moderno, você frequentemente precisa **adicionar arquivos a um arquivo tar** e compactá‑lo para reduzir o tamanho da implantação e os tempos de transferência de rede. Seja preparando um backup, agrupando recursos para upload na nuvem ou criando um pacote de distribuição, um arquivo tar.lz oferece o melhor dos dois mundos: agrupamento simples de arquivos mais compressão LZ de alta taxa. Este tutorial orienta você por uma implementação limpa e pronta para produção usando Aspose.Zip para .NET.

## Respostas rápidas
- **Qual biblioteca devo usar?** Aspose.Zip for .NET.  
- **Quanto tempo leva a implementação?** Cerca de 5‑10 minutos para um exemplo básico.  
- **Preciso de licença?** Um teste gratuito funciona para testes; uma licença comercial é necessária para produção.  
- **Quais versões do .NET são suportadas?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Posso compactar vários arquivos de uma vez?** Sim – basta adicionar mais entradas antes de salvar.

## Como adicionar arquivos a um arquivo tar usando Aspose.Zip para .NET?

Carregue seus arquivos de origem, crie uma instância de `TarArchive`, adicione cada arquivo com `CreateEntry` e finalize chamando `SaveLzipped`. A classe `TarArchive` representa um contêiner TAR que pode conter vários arquivos. O método `CreateEntry` adiciona uma entrada de arquivo ao arquivo. A biblioteca constrói a estrutura TAR e aplica compressão LZMA internamente, gerando um único arquivo `*.tar.lz` em apenas algumas linhas de código. Isso funciona de forma consistente no Windows, Linux e macOS sem dependências nativas.

## O que é compressão tar.lz?

`tar.lz` é um arquivo TAR que foi compactado usando o algoritmo LZMA (frequentemente referido simplesmente como **LZ**). Ele combina a simplicidade do agrupamento de arquivos do TAR com a alta taxa de compressão do LZ, tornando‑o ideal para arquivos de backup, distribuição de pacotes ou qualquer cenário onde a largura de banda é importante.

## Por que usar Aspose.Zip para .NET?

Aspose.Zip fornece uma solução totalmente gerenciada e multiplataforma que cria arquivos TAR, ZIP e baseados em LZ sem ferramentas externas, suporta **mais de 35 formatos de arquivo**, e oferece até **30 % melhor compressão** em arquivos grandes. A biblioteca também oferece exceções detalhadas para tratamento de erros robusto, integra‑se perfeitamente com frameworks de logging do .NET e fornece eventos de progresso para operações de longa duração.

## Pré-requisitos
- **Biblioteca Aspose.Zip para .NET** – faça o download na [página de download do Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Uma pasta que contém os arquivos que você deseja arquivar. O caminho para essa pasta será armazenado na variável `dataDir` (você a definirá na Etapa 3).

## Importar namespaces
Adicione os namespaces necessários para que o compilador saiba onde encontrar as classes que usaremos.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Como criar um arquivo tar.lz – guia passo a passo

### Etapa 1: compactar um único arquivo
A classe `TarArchive` é o objeto de nível superior do Aspose.Zip que representa um único arquivo TAR na memória.

**Explicação**

- `new TarArchive()` cria um contêiner TAR vazio.  
- `CreateEntry` adiciona o arquivo `alice29.txt` do seu `dataDir`.  
- `SaveLzipped` grava o arquivo no disco e aplica compressão LZ, produzindo `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Etapa 2: compactar vários arquivos em um único arquivo
`CreateEntry` adiciona uma nova entrada de arquivo ao arquivo. Você pode chamá‑lo repetidamente para agrupar quantos arquivos forem necessários.

**Explicação**

- O código segue o mesmo padrão da Etapa 1, mas adiciona uma segunda entrada (`lcet10.txt`).  
- Você pode repetir `CreateEntry` quantas vezes forem necessárias; a biblioteca mantém automaticamente a estrutura interna do TAR.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Etapa 3: especificar o diretório do documento
Defina `dataDir` para um caminho de pasta totalmente qualificado, por exemplo, `@"C:\\MyFiles\\"`. Manter o diretório em uma variável torna o código reutilizável e mais fácil de manter.

```csharp
string dataDir = "Your Document Directory";
```

## Como compactar arquivos tar.lz com Aspose.Zip para .NET?

Instancie um `TarArchive`, adicione cada arquivo de origem com `CreateEntry` e, em seguida, chame `SaveLzipped`. A API gerencia o buffer de streams e a compressão LZMA, de modo que você obtém um arquivo compacto `*.tar.lz` sem gravar arquivos intermediários no disco.

## Como criar um arquivo tar.lz usando Aspose.Zip para .NET?

Crie um objeto `TarArchive`, alimente‑o com os arquivos desejados via `CreateEntry` e, finalmente, invoque `SaveLzipped`. O método grava o arquivo compactado diretamente no local de destino, suportando arquivos de até **2 GB** sem carregar todo o conteúdo na memória.

## Armadilhas comuns e solução de problemas
| Sintoma | Causa provável | Correção |
|---------|----------------|----------|
| `FileNotFoundException` ao executar o exemplo | `dataDir` aponta para uma pasta inexistente ou o nome do arquivo está escrito incorretamente | Verifique o caminho e os nomes dos arquivos; use `Path.Combine` para segurança. |
| O arquivo de saída tem **0 KB** | `archive.SaveLzipped` foi chamado antes de adicionar quaisquer entradas | Garanta que ao menos uma chamada `CreateEntry` preceda `SaveLzipped`. |
| A compressão parece lenta | Arquivos grandes com tamanho de buffer padrão | Considere processar arquivos em blocos ou usar I/O assíncrono se o desempenho for crítico. |

## Perguntas frequentes

**Q:** Posso compactar arquivos de qualquer tamanho usando Aspose.Zip para .NET?  
A: Sim, a biblioteca lida tanto com arquivos pequenos quanto muito grandes; ela pode processar arquivos de até **2 GB** sem carregar todo o arquivo na memória.

**Q:** O código é compatível com a versão mais recente do Aspose.Zip?  
A: O exemplo tem como alvo a versão atual; mantenha sempre o pacote NuGet atualizado para correções de bugs e novos recursos.

**Q:** Existem considerações de licenciamento?  
A: Uma licença comercial é necessária para uso em produção. Veja os detalhes de licenciamento no [site da Aspose](https://purchase.aspose.com/buy).

**Q:** Posso usar isso em um projeto comercial?  
A: Absolutamente – uma vez que você tenha uma licença válida, pode incorporar a biblioteca em qualquer aplicação comercial.

**Q:** Onde posso obter ajuda se encontrar problemas?  
A: Visite o [fórum do Aspose.Zip](https://forum.aspose.com/c/zip/37) para suporte da comunidade e assistência oficial.

---

**Última atualização:** 2026-12-14  
**Testado com:** Aspose.Zip for .NET (latest release)  
**Autor:** Aspose  

## Tutoriais relacionados

- [Criar arquivo tar e adicionar arquivos ao tar com Aspose.Zip para .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Como compactar tar e criar TarBz2 com Aspose.Zip para .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Adicionar arquivos ao tar e criar arquivo tarxz com Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}