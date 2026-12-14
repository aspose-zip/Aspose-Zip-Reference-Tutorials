---
date: 2026-12-14
description: Πώς να συμπιέσετε φάκελο σε .NET χρησιμοποιώντας Aspose.Zip – μάθετε
  να συμπιέζετε κατάλογο σε zip και να εξάγετε zip σε κατάλογο με κώδικα step‑by‑step
  και best practices.
images:
- /net/directory-and-folder-compression/decompress-folder/og-image.png
keywords:
- compress directory to zip
- zip folder programmatically
- extract zip to directory
- extract zip archive .net
- how to zip folder
lastmod: 2026-12-14
linktitle: Αποσυμπίεση φακέλου
og_description: Μάθετε πώς να συμπιέσετε φάκελο σε .NET χρησιμοποιώντας Aspose.Zip.
  Αυτός ο οδηγός σας δείχνει step‑by‑step πώς να συμπιέσετε έναν κατάλογο σε αρχείο
  zip και να τον εξάγετε ξανά σε φάκελο, με κώδικα best‑practice και performance tips.
og_image_alt: Screenshot of Aspose.Zip .NET code compressing and extracting a folder
og_title: Πώς να συμπιέσετε φάκελο – Συμπίεση και εξαγωγή με Aspose.Zip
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
title: Πώς να συμπιέσετε φάκελο – Συμπίεση καταλόγου με Aspose.Zip για .NET
url: /el/net/directory-and-folder-compression/decompress-folder/
weight: 11
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να συμπιέσετε φάκελο – συμπίεση καταλόγου με Aspose.Zip για .NET

Αν ψάχνετε για μια σαφή, **compress directory to zip** λύση σε μια εφαρμογή .NET, βρεθήκατε στο σωστό μέρος. Σε αυτό το tutorial θα περάσουμε από όλη τη ροή εργασίας—πρώτα θα **compress directory to zip**, μετά θα σας δείξουμε τα ακριβή βήματα για **extract zip to directory** (δηλαδή πώς να αποσυμπιέσετε φάκελο). Στο τέλος θα έχετε ένα επαναχρησιμοποιήσιμο, προγραμματιστικό μοτίβο για λειτουργίες zip φακέλου που λειτουργεί σε .NET Framework, .NET Core και .NET 5/6+.

## Σύντομες απαντήσεις
Η μέθοδος `Archive.ExtractToDirectory` εξάγει όλα τα στοιχεία από ένα αρχείο zip σε έναν καθορισμένο φάκελο.

- **Τι σημαίνει “compress directory to zip”;** Σημαίνει τη μετατροπή των περιεχομένων ενός φακέλου σε ένα ενιαίο αρχείο .zip.  
- **Πώς εξάγω zip σε φάκελο;** Χρησιμοποιήστε τη μέθοδο `Archive.ExtractToDirectory` όπως φαίνεται στον οδηγό.  
- **Ποιες εκδόσεις .NET υποστηρίζονται;** Όλες οι σύγχρονες εκδόσεις .NET Framework, .NET Core και .NET 5/6+.  
- **Απαιτείται άδεια για παραγωγή;** Ναι, απαιτείται εμπορική άδεια Aspose.Zip για χρήση εκτός δοκιμής.  
- **Μπορώ να αυτοματοποιήσω αυτό σε CI/CD pipelines;** Απόλυτα—απλώς προσθέστε τον ίδιο κώδικα στα scripts κατασκευής.

## Τι είναι το “how to zip folder”;
**How to zip folder** είναι η διαδικασία λήψης κάθε αρχείου και υποφακέλου μέσα σε έναν κατάλογο και συσκευασίας τους σε ένα ενιαίο συμπιεσμένο αρχείο .zip. Αυτή η λειτουργία μειώνει το μέγεθος αποθήκευσης, επιταχύνει τις μεταφορές δικτύου και δημιουργεί ένα φορητό πακέτο που μπορεί να μεταφερθεί ή να ελεγχθεί εκδοσιακά ως μια ενιαία οντότητα.

## Γιατί να χρησιμοποιήσετε το Aspose.Zip για .NET;
Το Aspose.Zip παρέχει ένα **pure‑managed** API που δεν απαιτεί εγγενή DLLs, υποστηρίζει **50+** μορφές εισόδου και εξόδου, και μπορεί να διαχειριστεί αρχεία μεγαλύτερα από 2 GB χωρίς να φορτώνει ολόκληρο το αρχείο στη μνήμη. Προσφέρει επίσης ενσωματωμένη προστασία με κωδικό πρόσβασης, διαχείριση ονομάτων αρχείων Unicode, και streaming που διατηρεί τη χρήση μνήμης κάτω από 10 MB ακόμη και για αρχεία πολλαπλών gigabyte, καθιστώντας το ιδανικό για σενάρια υψηλής απόδοσης στο server‑side.

## Προαπαιτούμενα
- **Aspose.Zip for .NET** βιβλιοθήκη εγκατεστημένη (κατεβάστε τη βιβλιοθήκη Aspose.Zip .NET [εδώ](https://releases.aspose.com/zip/net/)).  
- Ένας φάκελος στον δίσκο που θέλετε να αρχειοθετήσετε – ορίστε τη διαδρομή του στη μεταβλητή `dataDir`.  
- Περιβάλλον ανάπτυξης .NET (Visual Studio, VS Code ή οποιοδήποτε IDE προτιμάτε).  

## Εισαγωγή namespaces
Πρώτα, φέρτε τα απαιτούμενα namespaces στο πεδίο ορατότητας:

```csharp
using Aspose.Zip;
using System.IO;
```

## Συμπίεση καταλόγου σε zip – οδηγός βήμα‑βήμα

### Βήμα 1: Συμπίεση φακέλου προγραμματιστικά
`CompressDirectory` είναι μια βοηθητική κλάση που δημιουργεί ένα αρχείο zip από μια διαδρομή φακέλου.  
Η κλάση `CompressDirectory` παρέχει μια στατική μέθοδο `Run` που δημιουργεί ένα αρχείο zip από έναν φάκελο.

Θα δημιουργήσουμε ένα αρχείο zip από τον κατάλογο που σκοπεύετε να αποσυμπιέσετε αργότερα. Η βοηθητική μέθοδος `CompressDirectory.Run()` κάνει τη βαριά δουλειά.

```csharp
string dataDir = "Your Document Directory";
CompressDirectory.Run();
```

> **Pro tip:** Το δείγμα `CompressDirectory` πακετάρει κάθε αρχείο στο `dataDir` στο `CompressDirectory_out.zip`. Μπορείτε να μετονομάσετε το αρχείο εξόδου ώστε να ταιριάζει με τις συμβάσεις ονοματοδοσίας σας.

### Βήμα 2: Εξαγωγή zip σε φάκελο – πώς να αποσυμπιέσετε φάκελο σε .NET

#### Βήμα 2.1: Άνοιγμα του αρχείου zip
Ανοίξτε το παραγόμενο αρχείο με ένα `FileStream`. Αυτό προετοιμάζει το αρχείο για ανάγνωση.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Open))
{
```

#### Βήμα 2.2: Δημιουργία αντικειμένου archive
Δημιουργήστε ένα αντικείμενο `Archive`, το οποίο αντιπροσωπεύει το κοντέινερ zip.

```csharp
    using (var archive = new Archive(zipFile))
    {
```

#### Βήμα 2.3: Εξαγωγή αρχείου zip .NET
Τέλος, εξάγετε τα περιεχόμενα σε έναν νέο φάκελο. Αυτό είναι το βήμα **extract zip to directory**.

```csharp
        archive.ExtractToDirectory(dataDir + "DecompressFolder_out");
    }
}
```

## Γιατί είναι σημαντικό
Η συμπίεση και η εξαγωγή φακέλων με την ίδια βιβλιοθήκη εγγυάται ότι η μορφή του αρχείου παραμένει συνεπής σε όλες τις λειτουργίες. Η χρήση του Aspose.Zip σημαίνει ότι έχετε μια ενιαία, καλά δοκιμασμένη διεπαφή API για και τις δύο πλευρές της ροής εργασίας, κάτι που απλοποιεί τη συντήρηση και μειώνει την πιθανότητα ασυμβατότητας.

- **Συνέπεια:** Η χρήση της ίδιας βιβλιοθήκης για τη συμπίεση και την εξαγωγή εγγυάται συμβατές μορφές αρχείων.  
- **Απόδοση:** Το Aspose.Zip μεταδίδει δεδομένα αποδοτικά, έτσι ακόμη και αρχεία πολλαπλών gigabyte διαχειρίζονται με χαμηλό φορτίο μνήμης.  
- **Ασφάλεια:** Η ενσωματωμένη υποστήριξη προστασίας με κωδικό σημαίνει ότι μπορείτε να ασφαλίσετε το αρχείο zip χωρίς επιπλέον κώδικα.

## Συνηθισμένες περιπτώσεις χρήσης
- **Αυτοματοποιημένα αντίγραφα ασφαλείας** – συμπιέστε έναν φάκελο καταγραφών (logs) κάθε νύχτα και αποθηκεύστε το σε αποθήκευση cloud.  
- **Πακέτα ανάπτυξης** – ομαδοποιήστε στατικά web assets πριν τη δημοσίευση σε διακομιστή.  
- **Ανταλλαγή δεδομένων** – στείλτε μια συλλογή αρχείων μεταξύ υπηρεσιών ως ένα ενιαίο αρχείο.

## Συνηθισμένα προβλήματα & λύσεις
| Σύμπτωμα | Πιθανή αιτία | Διόρθωση |
|---------|--------------|-----|
| `UnauthorizedAccessException` κατά την εξαγωγή | Ο φάκελος προορισμού είναι μόνο για ανάγνωση ή σε χρήση | Βεβαιωθείτε ότι η διαδρομή προορισμού είναι εγγράψιμη και δεν είναι κλειδωμένη |
| Κενός φάκελος εξόδου μετά την εξαγωγή | Λάθος διαδρομή αρχείου zip προέλευσης | Ελέγξτε ξανά ότι το `dataDir + "CompressDirectory_out.zip"` δείχνει στο σωστό αρχείο |
| Μεγάλα αρχεία προκαλούν OutOfMemoryException | Χρήση προεπιλεγμένου μεγέθους buffer σε πολύ μεγάλα αρχεία | Χρησιμοποιήστε `ArchiveOptions` για να αυξήσετε το μέγεθος του buffer ή μεταφέρετε τα αρχεία σε τμήματα |

## Συχνές ερωτήσεις

**Q: Μπορώ να χρησιμοποιήσω το Aspose.Zip για .NET με οποιονδήποτε τύπο αρχείου;**  
A: Ναι, το Aspose.Zip υποστηρίζει όλους τους τύπους αρχείων—κείμενο, δυαδικά, εικόνες, PDF και άλλα—επειδή αντιμετωπίζει τα αρχεία ως ροές byte χωρίς περιορισμούς μορφής.

**Q: Είναι το Aspose.Zip κατάλληλο για εφαρμογές μεγάλης κλίμακας;**  
A: Απόλυτα. Επεξεργάζεται αρχεία πολλαπλών gigabyte χρησιμοποιώντας λιγότερο από 10 MB RAM και μπορεί να συμπιέσει με ταχύτητες άνω των 150 MB/s σε τυπική CPU διακομιστή.

**Q: Πού μπορώ να βρω ολοκληρωμένη τεκμηρίωση για το Aspose.Zip για .NET;**  
A: Εξερευνήστε την αναλυτική τεκμηρίωση Aspose.Zip .NET [εδώ](https://reference.aspose.com/zip/net/).

**Q: Μπορώ να δοκιμάσω το Aspose.Zip πριν την αγορά;**  
A: Ναι, μια δωρεάν δοκιμή είναι διαθέσιμη στη [σελίδα λήψης Aspose.Zip](https://releases.aspose.com/).

**Q: Πώς μπορώ να λάβω υποστήριξη για το Aspose.Zip για .NET;**  
A: Επισκεφθείτε το [φόρουμ Aspose.Zip](https://forum.aspose.com/c/zip/37) για βοήθεια από την κοινότητα και επίσημη υποστήριξη.

---

**Τελευταία ενημέρωση:** 2026-12-14  
**Δοκιμή με:** Aspose.Zip 24.11 for .NET  
**Συγγραφέας:** Aspose  

## Σχετικά tutorials

- [Πώς να προσθέσετε φάκελο σε zip χρησιμοποιώντας Aspose.Zip για .NET – Συμπίεση αρχείων με FileInfo](/zip/net/file-compression/compress-files-fileinfo/)
- [συμπίεση πολλαπλών αρχείων c# – Απρόσκοπτη συμπίεση με Aspose.Zip για .NET](/zip/net/file-compression/compress-multiple-files/)
- [Πώς να εξάγετε zip σε φάκελο με Aspose.Zip για .NET](/zip/net/file-decompression/decompress-compressed-folder-directory/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}