---
date: 2026-12-14
description: Aspose.Zip for .NET API を使用して tar アーカイブにファイルを追加し、tar.lz ファイルを作成する方法を学びます。single‑file
  と multi‑file のシナリオをわかりやすい例で解説しています。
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
linktitle: TarLz への圧縮
og_description: Aspose.Zip for .NET を使用して tar アーカイブにファイルを追加し、tar.lz アーカイブを生成する方法を学びます。このガイドでは、single‑file
  と multi‑file の例、前提条件、トラブルシューティングのヒントを示しています。
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Aspose.Zip for .NET を使用して tar アーカイブにファイルを追加する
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
title: Aspose.Zip for .NET を使用して tar アーカイブにファイルを追加する
url: /ja/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Zip for .NET を使用して tar アーカイブにファイルを追加する

## クイック回答
- **どのライブラリを使用すべきですか？** Aspose.Zip for .NET.  
- **実装にどれくらい時間がかかりますか？** 基本的な例で約5〜10分です。  
- **ライセンスは必要ですか？** テストには無料トライアルで動作しますが、製品版には商用ライセンスが必要です。  
- **サポートされている .NET バージョンは？** .NET Framework 4.5 以上、.NET Core 3.1 以上、.NET 5/6/7。  
- **複数のファイルを同時に圧縮できますか？** はい、保存前にエントリを追加するだけです。

## Aspose.Zip for .NET を使用して tar アーカイブにファイルを追加する方法

ソースファイルを読み込み、`TarArchive` インスタンスを作成し、`CreateEntry` で各ファイルを追加し、最後に `SaveLzipped` を呼び出します。`TarArchive` クラスは複数ファイルを保持できる TAR コンテナを表します。`CreateEntry` メソッドはアーカイブにファイルエントリを追加します。ライブラリは内部で TAR 構造を構築し、LZMA 圧縮を適用して、数行のコードで単一の `*.tar.lz` ファイルを生成します。Windows、Linux、macOS でネイティブ依存関係なしに一貫して動作します。

## tar.lz 圧縮とは何ですか？

`tar.lz` は LZMA アルゴリズム（一般に **LZ** と呼ばれる）で圧縮された TAR アーカイブです。TAR のシンプルなファイルグルーピングと LZ の高圧縮率を組み合わせており、バックアップファイルやパッケージ配布、帯域幅が重要なシナリオに最適です。

## なぜ Aspose.Zip for .NET を使用するのか？

Aspose.Zip は純粋なマネージド、クロスプラットフォームのソリューションで、外部ツールなしで TAR、ZIP、LZ 系アーカイブを作成でき、**35 以上のアーカイブ形式** をサポートし、大容量ファイルで最大 **30 %** の圧縮率向上を実現します。詳細な例外情報で堅牢なエラーハンドリングを提供し、.NET のロギングフレームワークとスムーズに統合、長時間実行操作のための進行状況イベントも備えています。

## 前提条件
- **Aspose.Zip for .NET** ライブラリ – [Aspose.Zip .NET ダウンロードページ](https://releases.aspose.com/zip/net/) からダウンロードしてください。  
- アーカイブしたいファイルが入っているフォルダー。フォルダーへのパスは `dataDir` 変数に格納されます（Step 3 で設定します）。

## 名前空間のインポート
使用するクラスがどこにあるかコンパイラに認識させるため、必要な名前空間を追加します。

```csharp
using System;
using Aspose.Zip.Tar;
```

## tar.lz アーカイブの作成 – ステップバイステップガイド

### 手順 1: 単一ファイルを圧縮する
`TarArchive` クラスは、メモリ内の単一の TAR ファイルを表す Aspose.Zip の最上位オブジェクトです。  

**説明**

- `new TarArchive()` は空の TAR コンテナを作成します。  
- `CreateEntry` は `dataDir` から `alice29.txt` ファイルを追加します。  
- `SaveLzipped` はアーカイブをディスクに書き込み、LZ 圧縮を適用して `archive.tar.lz` を生成します。

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 手順 2: 1 つのアーカイブに複数ファイルを圧縮する
`CreateEntry` はアーカイブに新しいファイルエントリを追加します。必要なだけ繰り返し呼び出してファイルをバンドルできます。  

**説明**

- コードは手順 1 と同じパターンですが、2 番目のエントリ (`lcet10.txt`) を追加します。  
- 必要に応じて `CreateEntry` を繰り返し使用できます。ライブラリは内部の TAR 構造を自動的に維持します。

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### 手順 3: ドキュメントディレクトリを指定する
`dataDir` を完全修飾フォルダー パス（例: `@\"C:\\MyFiles\\\"`）に設定します。ディレクトリを変数に保持することで、コードの再利用性と保守性が向上します。

```csharp
string dataDir = "Your Document Directory";
```

## Aspose.Zip for .NET で tar.lz ファイルを圧縮する方法は？

`TarArchive` をインスタンス化し、`CreateEntry` で全ソースファイルを追加し、`SaveLzipped` を呼び出します。API はストリームバッファリングと LZMA 圧縮を処理するため、中間ファイルをディスクに書き出すことなくコンパクトな `*.tar.lz` ファイルが得られます。

## Aspose.Zip for .NET を使用して tar.lz アーカイブを作成する方法は？

`TarArchive` オブジェクトを作成し、`CreateEntry` で目的のファイルを供給し、最後に `SaveLzipped` を呼び出します。このメソッドは圧縮されたアーカイブを直接ターゲット位置に書き込み、全内容をメモリにロードせずに **2 GB** までのアーカイブをサポートします。

## よくある落とし穴とトラブルシューティング
| 症状 | 考えられる原因 | 対策 |
|------|----------------|------|
| `FileNotFoundException` がサンプル実行時に発生する | `dataDir` が存在しないフォルダーを指している、またはファイル名が間違っている | パスとファイル名を確認し、安全のために `Path.Combine` を使用してください。 |
| 出力ファイルが **0 KB** になる | `archive.SaveLzipped` がエントリを追加する前に呼び出された | `SaveLzipped` の前に少なくとも1つの `CreateEntry` 呼び出しがあることを確認してください。 |
| 圧縮が遅いように見える | デフォルトのバッファサイズで大きなファイルを処理している | パフォーマンスが重要な場合は、ファイルをチャンクで処理するか、非同期 I/O の使用を検討してください。 |

## よくある質問

**Q:** Aspose.Zip for .NET を使用して任意のサイズのファイルを圧縮できますか？  
**A:** はい、ライブラリは小さなファイルから非常に大きなファイルまで対応し、アーカイブ全体をメモリに読み込むことなく **2 GB** まで処理できます。

**Q:** コードは最新の Aspose.Zip リリースと互換性がありますか？  
**A:** サンプルは現在のバージョンを対象としています。バグ修正や新機能のために、NuGet パッケージは常に最新に保ってください。

**Q:** ライセンスに関する考慮点はありますか？  
**A:** 本番環境で使用するには商用ライセンスが必要です。ライセンスの詳細は [Aspose のウェブサイト](https://purchase.aspose.com/buy) をご覧ください。

**Q:** 商用プロジェクトで使用できますか？  
**A:** もちろんです。有効なライセンスがあれば、ライブラリを任意の商用アプリケーションに組み込むことができます。

**Q:** 問題が発生した場合、どこでサポートを受けられますか？  
**A:** コミュニティサポートと公式支援のために、[Aspose.Zip フォーラム](https://forum.aspose.com/c/zip/37) をご利用ください。

**最終更新日:** 2026-12-14  
**テスト環境:** Aspose.Zip for .NET（最新リリース）  
**作者:** Aspose  

## 関連チュートリアル

- [Aspose.Zip for .NET で tar アーカイブを作成し、ファイルを tar に追加する](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Aspose.Zip for .NET で tar を圧縮し、TarBz2 を作成する方法](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Aspose.Zip でファイルを tar に追加し、tarxz アーカイブを作成する](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}