---
date: 2026-12-14
description: Apprenez comment ajouter des fichiers à une archive tar et créer un fichier
  tar.lz en utilisant l'API Aspose.Zip for .NET, en couvrant les scénarios mono‑fichier
  et multi‑fichier avec des exemples clairs.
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
linktitle: Compression en TarLz
og_description: Apprenez comment ajouter des fichiers à une archive tar et générer
  une archive tar.lz en utilisant Aspose.Zip for .NET. Le guide présente des exemples
  mono‑fichier et multi‑fichier, les prérequis et des conseils de dépannage.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Ajouter des fichiers à une archive tar avec Aspose.Zip for .NET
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
title: Ajouter des fichiers à une archive tar avec Aspose.Zip for .NET
url: /fr/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Ajouter des fichiers à une archive tar avec Aspose.Zip pour .NET

Dans le développement .NET moderne, vous devez souvent **ajouter des fichiers à une archive tar** et les compresser afin de réduire la taille du déploiement et les temps de transfert réseau. Que vous prépariez une sauvegarde, regroupiez des ressources pour un téléchargement cloud, ou créiez un package de distribution, une archive tar.lz vous offre le meilleur des deux mondes : un regroupement de fichiers simple combiné à une compression LZ à haut taux. Ce tutoriel vous guide à travers une implémentation propre et prête pour la production en utilisant Aspose.Zip pour .NET.

## Réponses rapides
- **Quelle bibliothèque dois‑je utiliser ?** Aspose.Zip for .NET.  
- **Combien de temps prend l'implémentation ?** Environ 5‑10 minutes pour un exemple de base.  
- **Ai‑je besoin d'une licence ?** Un essai gratuit fonctionne pour les tests ; une licence commerciale est requise pour la production.  
- **Quelles versions de .NET sont prises en charge ?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Puis‑je compresser plusieurs fichiers à la fois ?** Oui – il suffit d’ajouter plus d’entrées avant d’enregistrer.

## Comment ajouter des fichiers à une archive tar en utilisant Aspose.Zip pour .NET ?

Chargez vos fichiers source, créez une instance `TarArchive`, ajoutez chaque fichier avec `CreateEntry`, puis terminez en appelant `SaveLzipped`. La classe `TarArchive` représente un conteneur TAR pouvant contenir plusieurs fichiers. La méthode `CreateEntry` ajoute une entrée de fichier à l'archive. La bibliothèque construit la structure TAR et applique la compression LZMA en interne, produisant un seul fichier `*.tar.lz` en quelques lignes de code seulement. Cela fonctionne de manière cohérente sous Windows, Linux et macOS sans aucune dépendance native.

## Qu'est‑ce que la compression tar.lz ?

`tar.lz` est une archive TAR qui a été compressée à l'aide de l'algorithme LZMA (souvent simplement appelé **LZ**). Elle combine la simplicité du regroupement de fichiers de TAR avec le taux de compression élevé de LZ, ce qui la rend idéale pour les fichiers de sauvegarde, la distribution de packages ou tout scénario où la bande passante est importante.

## Pourquoi utiliser Aspose.Zip pour .NET ?

Aspose.Zip fournit une solution purement gérée, multiplateforme, qui crée des archives TAR, ZIP et basées sur LZ sans outils externes, prend en charge **plus de 35 formats d'archive** et offre jusqu'à **30 % de compression supplémentaire** sur les gros fichiers. La bibliothèque propose également des exceptions détaillées pour une gestion d'erreurs robuste, s'intègre parfaitement aux frameworks de journalisation .NET, et fournit des événements de progression pour les opérations de longue durée.

## Prérequis
- **Aspose.Zip for .NET** library – téléchargez‑la depuis la [page de téléchargement Aspose.Zip .NET](https://releases.aspose.com/zip/net/).  
- Un dossier contenant les fichiers que vous souhaitez archiver. Le chemin de ce dossier sera stocké dans la variable `dataDir` (vous le définirez à l'étape 3).

## Importer les espaces de noms
Ajoutez les espaces de noms requis afin que le compilateur sache où trouver les classes que nous utiliserons.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Comment créer une archive tar.lz – guide étape par étape

### Étape 1 : compresser un seul fichier
La classe `TarArchive` est l'objet de niveau supérieur d'Aspose.Zip qui représente un fichier TAR unique en mémoire.  

**Explication**

- `new TarArchive()` crée un conteneur TAR vide.  
- `CreateEntry` ajoute le fichier `alice29.txt` depuis votre `dataDir`.  
- `SaveLzipped` écrit l'archive sur le disque et applique la compression LZ, produisant `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Étape 2 : compresser plusieurs fichiers dans une même archive
`CreateEntry` ajoute une nouvelle entrée de fichier à l'archive. Vous pouvez l'appeler de manière répétée pour regrouper autant de fichiers que nécessaire.  

**Explication**

- Le code suit le même schéma que l'étape 1, mais ajoute une deuxième entrée (`lcet10.txt`).  
- Vous pouvez répéter `CreateEntry` autant de fois que nécessaire ; la bibliothèque maintient automatiquement la structure TAR interne.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Étape 3 : spécifier votre répertoire de documents
Définissez `dataDir` sur un chemin de dossier complet, par ex., `@"C:\MyFiles\"`. Conserver le répertoire dans une variable rend le code réutilisable et plus facile à maintenir.

```csharp
string dataDir = "Your Document Directory";
```

## Comment compresser des fichiers tar.lz avec Aspose.Zip pour .NET ?

Instanciez un `TarArchive`, ajoutez chaque fichier source avec `CreateEntry`, puis appelez `SaveLzipped`. L'API gère le tamponnage des flux et la compression LZMA, de sorte que vous obtenez un fichier `*.tar.lz` compact sans écrire de fichiers intermédiaires sur le disque.

## Comment créer une archive tar.lz en utilisant Aspose.Zip pour .NET ?

Créez un objet `TarArchive`, alimentez‑le avec les fichiers souhaités via `CreateEntry`, puis invoquez `SaveLzipped`. La méthode écrit l'archive compressée directement à l'emplacement cible, prenant en charge des archives jusqu'à **2 Go** sans charger l'intégralité du contenu en mémoire.

## Pièges courants & dépannage

| Symptôme | Cause probable | Solution |
|----------|----------------|----------|
| `FileNotFoundException` lors de l'exécution de l'exemple | `dataDir` pointe vers un dossier inexistant ou le nom du fichier est mal orthographié | Vérifiez le chemin et les noms de fichiers ; utilisez `Path.Combine` par précaution. |
| Le fichier de sortie est **0 KB** | `archive.SaveLzipped` a été appelé avant l'ajout de toute entrée | Assurez‑vous qu'au moins un appel à `CreateEntry` précède `SaveLzipped`. |
| La compression semble lente | Fichiers volumineux avec la taille de tampon par défaut | Envisagez de traiter les fichiers par blocs ou d'utiliser une I/O asynchrone si la performance est critique. |

## Questions fréquemment posées

**Q:** Puis‑je compresser des fichiers de n'importe quelle taille avec Aspose.Zip pour .NET ?  
A: Oui, la bibliothèque gère à la fois les petits et les très gros fichiers ; elle peut traiter des archives jusqu'à **2 Go** sans charger l'archive complète en mémoire.

**Q:** Le code est‑il compatible avec la dernière version d'Aspose.Zip ?  
A: L'exemple cible la version actuelle ; assurez‑vous de toujours garder le package NuGet à jour pour les corrections de bugs et les nouvelles fonctionnalités.

**Q:** Existe‑t‑il des considérations de licence ?  
A: Une licence commerciale est requise pour une utilisation en production. Voir les détails de licence sur le [site Aspose](https://purchase.aspose.com/buy).

**Q:** Puis‑je l'utiliser dans un projet commercial ?  
A: Absolument — une fois que vous disposez d'une licence valide, vous pouvez intégrer la bibliothèque dans n'importe quelle application commerciale.

**Q:** Où puis‑je obtenir de l'aide si je rencontre des problèmes ?  
A: Visitez le [forum Aspose.Zip](https://forum.aspose.com/c/zip/37) pour le support communautaire et l'assistance officielle.

---

**Dernière mise à jour:** 2026-12-14  
**Testé avec:** Aspose.Zip for .NET (latest release)  
**Auteur:** Aspose  

---

## Tutoriels associés

- [Créer une archive tar et ajouter des fichiers à tar avec Aspose.Zip pour .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Comment compresser tar et créer TarBz2 avec Aspose.Zip pour .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Ajouter des fichiers à tar et créer une archive tarxz avec Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}