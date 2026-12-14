---
date: 2026-12-14
description: Μάθετε πώς να προσθέτετε αρχεία σε αρχείο tar και να δημιουργείτε αρχείο
  tar.lz χρησιμοποιώντας το Aspose.Zip for .NET API, καλύπτοντας σενάρια single‑file
  και multi‑file με σαφή παραδείγματα.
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
linktitle: Συμπίεση σε TarLz
og_description: Μάθετε πώς να προσθέτετε αρχεία σε αρχείο tar και να δημιουργείτε
  αρχείο tar.lz χρησιμοποιώντας το Aspose.Zip for .NET. Ο οδηγός παρουσιάζει παραδείγματα
  single‑file και multi‑file, προαπαιτούμενα και συμβουλές αντιμετώπισης προβλημάτων.
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Προσθήκη αρχείων σε αρχείο tar με Aspose.Zip for .NET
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
title: Προσθήκη αρχείων σε αρχείο tar με Aspose.Zip for .NET
url: /el/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Προσθήκη αρχείων σε αρχείο tar με Aspose.Zip για .NET

Στη σύγχρονη ανάπτυξη .NET, συχνά χρειάζεται να **προσθέσετε αρχεία σε ένα αρχείο tar** και να το συμπιέσετε για να μειώσετε το μέγεθος της ανάπτυξης και τους χρόνους μεταφοράς δικτύου. Είτε προετοιμάζετε ένα αντίγραφο ασφαλείας, είτε ομαδοποιείτε πόρους για μεταφόρτωση στο cloud, είτε δημιουργείτε ένα πακέτο διανομής, ένα αρχείο tar.lz σας προσφέρει το καλύτερο και από τα δύο: απλή ομαδοποίηση αρχείων συν υψηλή αναλογία συμπίεσης LZ. Αυτό το tutorial σας καθοδηγεί μέσα από μια καθαρή, έτοιμη για παραγωγή υλοποίηση χρησιμοποιώντας το Aspose.Zip για .NET.

## Σύντομες απαντήσεις
- **Ποια βιβλιοθήκη πρέπει να χρησιμοποιήσω;** Aspose.Zip for .NET.  
- **Πόσο διαρκεί η υλοποίηση;** Περίπου 5‑10 λεπτά για ένα βασικό παράδειγμα.  
- **Χρειάζομαι άδεια;** Μια δωρεάν δοκιμή λειτουργεί για δοκιμές· απαιτείται εμπορική άδεια για παραγωγή.  
- **Ποιες εκδόσεις .NET υποστηρίζονται;** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **Μπορώ να συμπιέσω πολλαπλά αρχεία ταυτόχρονα;** Ναι – απλώς προσθέστε περισσότερες καταχωρήσεις πριν από την αποθήκευση.

## Πώς να προσθέσετε αρχεία σε αρχείο tar χρησιμοποιώντας το Aspose.Zip για .NET;

Φορτώστε τα αρχεία προέλευσης, δημιουργήστε μια παρουσία `TarArchive`, προσθέστε κάθε αρχείο με `CreateEntry` και ολοκληρώστε καλώντας το `SaveLzipped`. Η κλάση `TarArchive` αντιπροσωπεύει ένα κοντέινερ TAR που μπορεί να περιέχει πολλαπλά αρχεία. Η μέθοδος `CreateEntry` προσθέτει μια καταχώρηση αρχείου στο αρχείο. Η βιβλιοθήκη δημιουργεί τη δομή TAR και εφαρμόζει εσωτερικά συμπίεση LZMA, παραδίδοντας ένα μόνο αρχείο `*.tar.lz` σε λίγες γραμμές κώδικα. Αυτό λειτουργεί σταθερά σε Windows, Linux και macOS χωρίς καμία εγγενή εξάρτηση.

## Τι είναι η συμπίεση tar.lz;

`tar.lz` είναι ένα αρχείο TAR που έχει συμπιεστεί χρησιμοποιώντας τον αλγόριθμο LZMA (συχνά αναφέρεται απλώς ως **LZ**). Συνδυάζει την απλότητα της ομαδοποίησης αρχείων του TAR με την υψηλή αναλογία συμπίεσης του LZ, καθιστώντας το ιδανικό για αρχεία αντιγράφων ασφαλείας, διανομή πακέτων ή οποιοδήποτε σενάριο όπου η ταχύτητα δικτύου είναι σημαντική.

## Γιατί να χρησιμοποιήσετε το Aspose.Zip για .NET;

Το Aspose.Zip παρέχει μια καθαρά διαχειριζόμενη,跨平台 λύση που δημιουργεί αρχεία TAR, ZIP και βασισμένα σε LZ χωρίς εξωτερικά εργαλεία, υποστηρίζει **35+ μορφές αρχείων**, και προσφέρει έως και **30 % καλύτερη συμπίεση** σε μεγάλα αρχεία. Η βιβλιοθήκη προσφέρει επίσης λεπτομερείς εξαιρέσεις για ανθεκτικό χειρισμό σφαλμάτων, ενσωματώνεται ομαλά με τα πλαίσια καταγραφής του .NET, και παρέχει συμβάντα προόδου για λειτουργίες μεγάλης διάρκειας.

## Προαπαιτούμενα
- **Aspose.Zip for .NET** library – κατεβάστε το από τη [Aspose.Zip .NET download page](https://releases.aspose.com/zip/net/).  
- Ένας φάκελος που περιέχει τα αρχεία που θέλετε να αρχειοθετήσετε. Η διαδρομή σε αυτόν το φάκελο θα αποθηκευτεί στη μεταβλητή `dataDir` (θα τη ρυθμίσετε στο Βήμα 3).

## Εισαγωγή namespaces
Προσθέστε τα απαιτούμενα namespaces ώστε ο μεταγλωττιστής να γνωρίζει πού βρίσκονται οι κλάσεις που θα χρησιμοποιήσουμε.

```csharp
using System;
using Aspose.Zip.Tar;
```

## Πώς να δημιουργήσετε αρχείο tar.lz – οδηγός βήμα‑βήμα

### Βήμα 1: συμπίεση ενός μόνο αρχείου
Η κλάση `TarArchive` είναι το κορυφαίο αντικείμενο του Aspose.Zip που αντιπροσωπεύει ένα μόνο αρχείο TAR στη μνήμη.  

**Εξήγηση**

- `new TarArchive()` δημιουργεί ένα κενό κοντέινερ TAR.  
- `CreateEntry` προσθέτει το αρχείο `alice29.txt` από το `dataDir` σας.  
- `SaveLzipped` γράφει το αρχείο στο δίσκο και εφαρμόζει συμπίεση LZ, παράγοντας το `archive.tar.lz`.

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Βήμα 2: συμπίεση πολλαπλών αρχείων σε ένα αρχείο
`CreateEntry` προσθέτει μια νέα καταχώρηση αρχείου στο αρχείο. Μπορείτε να το καλέσετε επανειλημμένα για να ομαδοποιήσετε όσα αρχεία χρειάζεστε.  

**Εξήγηση**

- Ο κώδικας ακολουθεί το ίδιο μοτίβο με το Βήμα 1, αλλά προσθέτει μια δεύτερη καταχώρηση (`lcet10.txt`).  
- Μπορείτε να επαναλάβετε το `CreateEntry` όσες φορές χρειάζεται· η βιβλιοθήκη διατηρεί αυτόματα τη εσωτερική δομή TAR.

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### Βήμα 3: καθορίστε τον φάκελο εγγράφων σας
Ορίστε το `dataDir` σε μια πλήρη διαδρομή φακέλου, π.χ., `@"C:\\MyFiles\\"`. Η διατήρηση του φακέλου σε μια μεταβλητή κάνει τον κώδικα επαναχρησιμοποιήσιμο και πιο εύκολο στη συντήρηση.

```csharp
string dataDir = "Your Document Directory";
```

## Πώς να συμπιέσετε αρχεία tar.lz με το Aspose.Zip για .NET;

Δημιουργήστε μια `TarArchive`, προσθέστε κάθε αρχείο προέλευσης με `CreateEntry`, και στη συνέχεια καλέστε το `SaveLzipped`. Το API διαχειρίζεται την προσωρινή αποθήκευση ροών και τη συμπίεση LZMA, ώστε να λαμβάνετε ένα συμπαγές αρχείο `*.tar.lz` χωρίς να γράφετε ενδιάμεσα αρχεία στο δίσκο.

## Πώς να δημιουργήσετε αρχείο tar.lz χρησιμοποιώντας το Aspose.Zip για .NET;

Δημιουργήστε ένα αντικείμενο `TarArchive`, τροφοδοτήστε το με τα επιθυμητά αρχεία μέσω του `CreateEntry` και τέλος καλέστε το `SaveLzipped`. Η μέθοδος γράφει το συμπιεσμένο αρχείο απευθείας στην επιθυμητή τοποθεσία, υποστηρίζοντας αρχεία έως **2 GB** χωρίς να φορτώνει όλο το περιεχόμενο στη μνήμη.

## Συνηθισμένα προβλήματα & αντιμετώπιση

| Σύμπτωμα | Πιθανή αιτία | Διόρθωση |
|----------|--------------|----------|
| `FileNotFoundException` κατά την εκτέλεση του δείγματος | `dataDir` δείχνει σε έναν ανύπαρκτο φάκελο ή το όνομα του αρχείου είναι λανθασμένο | Επαληθεύστε τη διαδρομή και τα ονόματα αρχείων· χρησιμοποιήστε `Path.Combine` για ασφάλεια. |
| Το αρχείο εξόδου είναι **0 KB** | `archive.SaveLzipped` κλήθηκε πριν προστεθούν καταχωρήσεις | Βεβαιωθείτε ότι τουλάχιστον μία κλήση `CreateEntry` προηγείται του `SaveLzipped`. |
| Η συμπίεση φαίνεται αργή | Μεγάλα αρχεία με προεπιλεγμένο μέγεθος buffer | Σκεφτείτε την επεξεργασία αρχείων σε τμήματα ή τη χρήση ασύγχρονης I/O εάν η απόδοση είναι κρίσιμη. |

## Συχνές ερωτήσεις

**Q:** Μπορώ να συμπιέσω αρχεία οποιουδήποτε μεγέθους χρησιμοποιώντας το Aspose.Zip για .NET;  
A: Ναι, η βιβλιοθήκη διαχειρίζεται τόσο μικρά όσο και πολύ μεγάλα αρχεία· μπορεί να επεξεργαστεί αρχεία έως **2 GB** χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη.

**Q:** Είναι ο κώδικας συμβατός με την τελευταία έκδοση του Aspose.Zip;  
A: Το δείγμα στοχεύει στην τρέχουσα έκδοση· διατηρείτε πάντα το πακέτο NuGet ενημερωμένο για διορθώσεις σφαλμάτων και νέες λειτουργίες.

**Q:** Υπάρχουν ζητήματα αδειοδότησης;  
A: Απαιτείται εμπορική άδεια για χρήση σε παραγωγή. Δείτε τις λεπτομέρειες αδειοδότησης στην [Aspose website](https://purchase.aspose.com/buy).

**Q:** Μπορώ να το χρησιμοποιήσω σε εμπορικό έργο;  
A: Απόλυτα – μόλις έχετε έγκυρη άδεια, μπορείτε να ενσωματώσετε τη βιβλιοθήκη σε οποιαδήποτε εμπορική εφαρμογή.

**Q:** Πού μπορώ να λάβω βοήθεια αν προκύψουν προβλήματα;  
A: Επισκεφθείτε το [Aspose.Zip forum](https://forum.aspose.com/c/zip/37) για υποστήριξη από την κοινότητα και επίσημη βοήθεια.

---

**Τελευταία ενημέρωση:** 2026-12-14  
**Δοκιμή με:** Aspose.Zip for .NET (latest release)  
**Συγγραφέας:** Aspose  

---

## Σχετικά μαθήματα

- [Δημιουργία αρχείου tar και προσθήκη αρχείων σε tar με Aspose.Zip για .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Πώς να συμπιέσετε tar και να δημιουργήσετε TarBz2 με Aspose.Zip για .NET](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Προσθήκη αρχείων σε tar και δημιουργία αρχείου tarxz με Aspose.Zip](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}