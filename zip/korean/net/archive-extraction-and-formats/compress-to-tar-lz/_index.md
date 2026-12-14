---
date: 2026-12-14
description: Aspose.Zip for .NET API를 사용하여 tar 아카이브에 파일을 추가하고 tar.lz 파일을 생성하는 방법을
  배우세요. 단일 파일 및 다중 파일 시나리오를 명확한 예제로 다룹니다.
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
linktitle: TarLz 압축
og_description: Aspose.Zip for .NET을 사용하여 tar 아카이브에 파일을 추가하고 tar.lz 아카이브를 생성하는 방법을
  배웁니다. 이 가이드는 단일 파일 및 다중 파일 예제, 사전 요구 사항 및 문제 해결 팁을 제공합니다.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Aspose.Zip for .NET을 사용하여 tar 아카이브에 파일 추가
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
title: Aspose.Zip for .NET을 사용하여 tar 아카이브에 파일 추가
url: /ko/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Zip for .NET을 사용하여 tar 아카이브에 파일 추가

현대 .NET 개발에서는 **tar 아카이브에 파일을 추가**하고 압축하여 배포 크기와 네트워크 전송 시간을 줄여야 할 때가 많습니다. 백업을 준비하거나, 클라우드 업로드를 위한 리소스를 번들링하거나, 배포 패키지를 만들 때, tar.lz 아카이브는 단순 파일 그룹화와 고압축률 LZ 압축이라는 두 장점을 모두 제공합니다. 이 튜토리얼에서는 Aspose.Zip for .NET을 사용한 깔끔하고 프로덕션 준비된 구현 방법을 단계별로 안내합니다.

## 빠른 답변
- **어떤 라이브러리를 사용해야 하나요?** Aspose.Zip for .NET.  
- **구현에 얼마나 걸리나요?** 기본 예제는 약 5‑10분 정도 소요됩니다.  
- **라이선스가 필요합니까?** 테스트용 무료 체험판을 사용할 수 있지만, 프로덕션에서는 상용 라이선스가 필요합니다.  
- **지원되는 .NET 버전은 무엇인가요?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **한 번에 여러 파일을 압축할 수 있나요?** 예 – 저장하기 전에 항목을 더 추가하면 됩니다.

## Aspose.Zip for .NET을 사용하여 tar 아카이브에 파일을 추가하는 방법?

소스 파일을 로드하고 `TarArchive` 인스턴스를 만든 뒤, `CreateEntry` 로 각 파일을 추가하고 `SaveLzipped` 로 저장합니다. `TarArchive` 클래스는 여러 파일을 담을 수 있는 TAR 컨테이너를 나타냅니다. `CreateEntry` 메서드는 파일 항목을 아카이브에 추가합니다. 라이브러리는 TAR 구조를 구축하고 내부적으로 LZMA 압축을 적용하여 몇 줄의 코드만으로 `*.tar.lz` 파일을 생성합니다. 이 방법은 Windows, Linux, macOS 모두에서 네이티브 의존성 없이 일관되게 동작합니다.

## tar.lz 압축이란?

`tar.lz`는 LZMA 알고리즘(일반적으로 **LZ**라 불림)으로 압축된 TAR 아카이브입니다. TAR의 간단한 파일 그룹화와 LZ의 높은 압축률을 결합하여 백업 파일, 패키지 배포 또는 대역폭이 중요한 모든 시나리오에 이상적입니다.

## 왜 Aspose.Zip for .NET을 사용해야 하나요?

Aspose.Zip은 외부 도구 없이도 TAR, ZIP 및 LZ 기반 아카이브를 생성할 수 있는 순수 관리형 크로스‑플랫폼 솔루션을 제공하며, **35개 이상의 아카이브 형식**을 지원하고 대용량 파일에서 **30 % 이상의 압축 효율**을 제공합니다. 또한 상세 예외를 제공해 견고한 오류 처리를 가능하게 하고, .NET 로깅 프레임워크와 원활히 통합되며, 장시간 작업을 위한 진행 이벤트도 지원합니다.

## 전제 조건
- **Aspose.Zip for .NET** 라이브러리 – [Aspose.Zip .NET 다운로드 페이지](https://releases.aspose.com/zip/net/)에서 다운로드합니다.  
- 아카이브할 파일이 들어 있는 폴더. 이 폴더 경로는 `dataDir` 변수에 저장됩니다(3단계에서 설정).

## 네임스페이스 가져오기
컴파일러가 사용할 클래스를 찾을 수 있도록 필요한 네임스페이스를 추가합니다.

```csharp
using System;
using Aspose.Zip.Tar;
```

## tar.lz 아카이브 만들기 – 단계별 가이드

### 단계 1: 단일 파일 압축
`TarArchive` 클래스는 메모리 내에서 단일 TAR 파일을 나타내는 Aspose.Zip의 최상위 객체입니다.  

**설명**

- `new TarArchive()`는 빈 TAR 컨테이너를 생성합니다.  
- `CreateEntry`는 `dataDir`에 있는 `alice29.txt` 파일을 추가합니다.  
- `SaveLzipped`는 아카이브를 디스크에 쓰고 LZ 압축을 적용하여 `archive.tar.lz`를 생성합니다.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 단계 2: 하나의 아카이브에 여러 파일 압축
`CreateEntry`는 아카이브에 새로운 파일 항목을 추가합니다. 필요에 따라 반복 호출하여 원하는 만큼 파일을 번들링할 수 있습니다.  

**설명**

- 코드는 단계 1과 동일한 패턴을 따르지만 두 번째 항목(`lcet10.txt`)을 추가합니다.  
- `CreateEntry`를 원하는 만큼 반복하면 됩니다; 라이브러리가 내부 TAR 구조를 자동으로 관리합니다.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 단계 3: 문서 디렉터리 지정
`dataDir`를 예를 들어 `@"C:\MyFiles\"`와 같은 완전한 폴더 경로로 설정합니다. 디렉터리를 변수에 보관하면 코드를 재사용하기 쉽고 유지 관리가 편해집니다.

```csharp
string dataDir = "Your Document Directory";
```

## Aspose.Zip for .NET을 사용하여 tar.lz 파일을 압축하는 방법?

`TarArchive`를 인스턴스화하고 `CreateEntry` 로 모든 소스 파일을 추가한 뒤 `SaveLzipped` 를 호출합니다. API가 스트림 버퍼링과 LZMA 압축을 처리하므로 중간 파일을 디스크에 쓰지 않고도 압축된 `*.tar.lz` 파일을 얻을 수 있습니다.

## Aspose.Zip for .NET을 사용하여 tar.lz 아카이브를 만드는 방법?

`TarArchive` 객체를 생성하고 `CreateEntry` 로 원하는 파일을 공급한 뒤 `SaveLzipped` 를 호출합니다. 이 메서드는 압축된 아카이브를 대상 위치에 직접 기록하며, 전체 내용을 메모리로 로드하지 않고도 **2 GB**까지의 아카이브를 지원합니다.

## 일반적인 함정 및 문제 해결
| 증상 | 가능한 원인 | 해결 방법 |
|---------|--------------|-----|
| `FileNotFoundException` when running the sample | `dataDir`가 존재하지 않는 폴더를 가리키거나 파일 이름이 잘못 표기됨 | 경로와 파일 이름을 확인하고, 안전하게 `Path.Combine`을 사용하세요. |
| Output file is **0 KB** | `archive.SaveLzipped`가 항목을 추가하기 전에 호출됨 | `SaveLzipped` 호출 전에 최소 하나의 `CreateEntry`가 실행되었는지 확인하세요. |
| Compression seems slow | 기본 버퍼 크기로 큰 파일을 처리 | 성능이 중요한 경우 파일을 청크로 처리하거나 비동기 I/O 사용을 고려하세요. |

## 자주 묻는 질문

**Q:** Aspose.Zip for .NET을 사용하면 어떤 크기의 파일이든 압축할 수 있나요?  
A: 예, 라이브러리는 작은 파일부터 매우 큰 파일까지 모두 처리하며, 전체 아카이브를 메모리에 로드하지 않고 **2 GB**까지 압축할 수 있습니다.

**Q:** 최신 Aspose.Zip 릴리스와 코드가 호환되나요?  
A: 샘플은 현재 버전을 대상으로 하며, 버그 수정 및 새로운 기능을 위해 NuGet 패키지를 항상 최신 상태로 유지하세요.

**Q:** 라이선스 관련 고려 사항이 있나요?  
A: 프로덕션 사용에는 상용 라이선스가 필요합니다. 자세한 내용은 [Aspose 웹사이트](https://purchase.aspose.com/buy)에서 확인하세요.

**Q:** 상업 프로젝트에 사용할 수 있나요?  
A: 물론입니다 – 유효한 라이선스를 보유하면 라이브러리를 어떤 상업 애플리케이션에도 임베드할 수 있습니다.

**Q:** 문제가 발생하면 어디서 도움을 받을 수 있나요?  
A: [Aspose.Zip 포럼](https://forum.aspose.com/c/zip/37)에서 커뮤니티 지원 및 공식 지원을 받을 수 있습니다.

---

**Last Updated:** 2026-12-14  
**Tested With:** Aspose.Zip for .NET (latest release)  
**Author:** Aspose  

---

## 관련 튜토리얼

- [Aspose.Zip for .NET을 사용하여 tar 아카이브 생성 및 파일 추가](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Aspose.Zip for .NET을 사용하여 tar 압축 및 TarBz2 생성 방법](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Aspose.Zip을 사용하여 파일을 tar에 추가하고 tarxz 아카이브 생성](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}