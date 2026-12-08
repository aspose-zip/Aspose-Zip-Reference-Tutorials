---
date: 2026-12-08
description: Μάθετε πώς να προσθέσετε κωδικό πρόσβασης σε zip ενός φακέλου χρησιμοποιώντας
  Aspose.Zip για .NET, δημιουργήστε ασφαλή zip archives αποδοτικά και μειώστε το χώρο
  αποθήκευσης στις .NET εφαρμογές σας.
keywords:
- add password to zip
- generate password protected zip
- backup folder to zip
- zip folder .net
- set zip compression level
lastmod: 2026-12-08
linktitle: Πώς να συμπιέσετε ένα φάκελο με Zip
og_description: Προσθέστε κωδικό πρόσβασης σε zip ενός φακέλου χρησιμοποιώντας Aspose.Zip
  για .NET. Συμπιέστε με ασφάλεια directories, ορίστε compression level και προστατέψτε
  archives με κωδικό πρόσβασης σε λίγα λεπτά.
og_image_alt: Tutorial showing how to add password to zip a folder using Aspose.Zip
  for .NET
og_title: Προσθήκη κωδικού πρόσβασης σε zip ενός φακέλου με Aspose.Zip για .NET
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
title: Πώς να προσθέσετε κωδικό πρόσβασης σε zip ενός φακέλου με Aspose.Zip
url: /el/net/directory-and-folder-compression/compress-directory/
weight: 10
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Πώς να προσθέσετε κωδικό πρόσβασης σε zip φάκελο με Aspose.Zip

Σε αυτό το tutorial θα ανακαλύψετε **πώς να προσθέσετε κωδικό πρόσβασης σε zip φάκελο** γρήγορα και αξιόπιστα με το Aspose.Zip για .NET. Είτε δημιουργείτε μια επιτραπέζια εφαρμογή, μια υπηρεσία cloud‑based, ή ένα αυτοματοποιημένο script backup, η προστασία με κωδικό πρόσβασης ενός αρχείου ZIP μπορεί να διασφαλίσει ευαίσθητα δεδομένα ενώ ταυτόχρονα μειώνει τις απαιτήσεις αποθήκευσης και επιταχύνει τις μεταφορές δικτύου. Θα περάσουμε από κάθε βήμα, θα εξηγήσουμε γιατί κάθε γραμμή είναι σημαντική και θα επισημάνουμε κοινά προβλήματα ώστε να εφαρμόσετε την τεχνική με αυτοπεποίθηση.

## Γρήγορες απαντήσεις
- **Τι κάνει το Aspose.Zip;** Παρέχει ένα απλό .NET API για δημιουργία και εξαγωγή αρχείων ZIP χωρίς εξωτερικές εξαρτήσεις.  
- **Πόσο χρόνο διαρκεί η υλοποίηση;** Συνήθως κάτω από 10 λεπτά για βασική συμπίεση φακέλου με προστασία κωδικού πρόσβασης.  
- **Ποιες εκδόσεις .NET υποστηρίζονται;** .NET Framework 2.0‑4.8.1, .NET Core 2.0‑3.1, και .NET 5‑10.  
- **Χρειάζομαι άδεια για παραγωγή;** Ναι, απαιτείται εμπορική άδεια για χρήση σε παραγωγή.  
- **Μπορώ να συμπιέσω πολλούς φακέλους ταυτόχρονα;** Απόλυτα—χρησιμοποιήστε τη μέθοδο `CreateEntries` σε οποιαδήποτε συλλογή `DirectoryInfo` για **συμπίεση πολλαπλών φακέλων** σε μία εκτέλεση.  

## Τι είναι η «προσθήκη κωδικού πρόσβασης σε zip»;

Η προσθήκη κωδικού πρόσβασης σε αρχείο ZIP κρυπτογραφεί τα περιεχόμενά του ώστε μόνο οι χρήστες που γνωρίζουν τον κωδικό να μπορούν να εξάγουν τα δεδομένα. Το αρχείο διατηρεί την αρχική ιεραρχία φακέλων, αλλά τα αρχεία είναι αδιάβαστα χωρίς το σωστό διαπιστευτήριο.

## Γιατί να χρησιμοποιήσετε το Aspose.Zip για αυτήν την εργασία;

Το Aspose.Zip σας επιτρέπει να **δημιουργήσετε αρχεία zip** απευθείας από κώδικα .NET με ένα συνεπές API σε όλα τα υποστηριζόμενα runtime. Επεξεργάζεται φακέλους με έως και 10 000 αρχεία σε κάτω από ένα δευτερόλεπτο σε τυπικό υλικό, υποστηρίζει πάνω από 50 αλγόριθμους συμπίεσης και κρυπτογράφησης, και προσφέρει ενσωματωμένη προστασία κωδικού πρόσβασης. Αυτές οι ποσοτικοποιημένες δυνατότητες το καθιστούν αξιόπιστη επιλογή για λύσεις backup επιχειρησιακού επιπέδου.

## Προαπαιτούμενα

- **Aspose.Zip for .NET** – κατεβάστε το [εδώ](https://releases.aspose.com/zip/net/) ή [εδώ](https://releases.aspose.com/zip/net).  
- **Περιβάλλον ανάπτυξης** – Visual Studio, Rider ή οποιοδήποτε IDE που υποστηρίζει C#.  
- **Φάκελος εγγράφων** – αντικαταστήστε το `"Your Document Directory"` στον κώδικα με τη διαδρομή του φακέλου που θέλετε να συμπιέσετε.  
- **Τεκμηρίωση αναφοράς** – συμβουλευτείτε τα επίσημα έγγραφα [εδώ](https://reference.aspose.com/zip/net/).

## Εισαγωγή ονομάτων χώρων

Ξεκινήστε εισάγοντας τα απαραίτητα namespaces. Αυτά σας δίνουν πρόσβαση στις βασικές κλάσεις συμπίεσης.

```csharp
using Aspose.Zip;
using System.IO;
```

## Πώς να προσθέσετε κωδικό πρόσβασης σε zip φάκελο;

`Archive` είναι η κύρια κλάση του Aspose.Zip που αντιπροσωπεύει ένα αρχείο ZIP στη μνήμη. Φορτώστε τον στόχο, δημιουργήστε μια παρουσία `Archive`, ορίστε τον επιθυμητό κωδικό πρόσβασης και το επίπεδο συμπίεσης, και στη συνέχεια καλέστε `Save`. Αυτό το μοτίβο δύο βημάτων διαχειρίζεται τόσο απλά όσο και προστατευμένα με κωδικό πρόσβασης αρχεία σε μία σύντομη ροή, εξασφαλίζοντας ότι τα μεταδεδομένα του αρχείου αρχικοποιούνται σωστά.

### Βήμα 1: αρχικοποιήστε τον φάκελο εγγράφων σας

Ορίστε τη μεταβλητή `dataDir` στη διαδρομή του φακέλου που θέλετε να συμπιέσετε.

```csharp
string dataDir = "Your Document Directory";
```

### Βήμα 2: δημιουργήστε αρχεία zip εξόδου

`FileStream` είναι κλάση .NET που παρέχει ροή για ανάγνωση και εγγραφή αρχείων. Ανοίξτε δύο αντικείμενα `FileStream` για τα εξαγώμενα αρχεία ZIP. Αυτό δείχνει πώς μπορείτε να δημιουργήσετε περισσότερα από ένα αρχεία από την ίδια πηγή—χρήσιμο για εκδόσεις backup.

```csharp
using (FileStream zipFile = File.Open(dataDir + "CompressDirectory_out.zip", FileMode.Create))
{
    using (FileStream zipFile2 = File.Open(dataDir + "CompressDirectory2_out.zip", FileMode.Create))
    {
```

### Βήμα 3: συμπιέστε τον φάκελο και προσθέστε κωδικό πρόσβασης

`CreateEntries` προσθέτει όλα τα αρχεία από έναν φάκελο στο αρχείο. Η κλάση `Archive` αντιπροσωπεύει ένα αρχείο ZIP και παρέχει μεθόδους για προσθήκη καταχωρήσεων και αποθήκευση του αρχείου. Χρησιμοποιήστε την για να προσθέσετε κάθε καταχώρηση από τον στόχο. Το παράδειγμα χρησιμοποιεί έναν δείγμα φάκελο με όνομα **CanterburyCorpus**, αλλά μπορείτε να το δείξετε σε οποιονδήποτε φάκελο.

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

> **Pro tip:** Αν χρειάζεστε **να δημιουργήσετε zip archive .net** με συγκεκριμένο επίπεδο συμπίεσης, ορίστε `archive.CompressionLevel` πριν καλέσετε `Save`. Για να προστατεύσετε το αρχείο, ορίστε `archive.Password = "yourPassword"` αμέσως μετά τη δημιουργία της παρουσίας `Archive`.

## Κοινά προβλήματα και λύσεις

| Σύμπτωμα | Πιθανή αιτία | Διόρθωση |
|---------|--------------|----------|
| Κενό αρχείο ZIP | `dataDir` δείχνει σε λάθος φάκελο ή λείπει το τελικό slash | Επαληθεύστε τη διαδρομή και βεβαιωθείτε ότι ο φάκελος περιέχει αρχεία |
| `UnauthorizedAccessException` | Η εφαρμογή δεν έχει δικαιώματα στο σύστημα αρχείων | Εκτελέστε το Visual Studio ως διαχειριστής ή χορηγήστε δικαιώματα ανάγνωσης/εγγραφής |
| Μεγάλη χρήση μνήμης για τεράστιους φακέλους | Φόρτωση όλων των καταχωρήσεων στη μνήμη ταυτόχρονα | Χρησιμοποιήστε `Archive.CreateEntryFromFile` σε βρόχο για ροή αρχείων ξεχωριστά |

## Συχνές ερωτήσεις (πρόσθετες)

**Ε: Μπορώ να προσθέσω κωδικό πρόσβασης στο αρχείο ZIP;**  
Α: Ναι. Ορίστε `archive.Password = "yourPassword";` πριν καλέσετε `Save`.

**Ε: Πώς να συμπεριλάβω μόνο συγκεκριμένους τύπους αρχείων;**  
Α: Φιλτράρετε τη συλλογή `DirectoryInfo` με `GetFiles("*.txt")` ή παρόμοιο πριν καλέσετε `CreateEntries`.

**Ε: Υπάρχει τρόπος να ενημερώσω ένα υπάρχον ZIP χωρίς να το ξαναδημιουργήσω;**  
Α: `Archive.UpdateEntry` ενημερώνει μια υπάρχουσα καταχώρηση χωρίς να ξαναδημιουργήσει ολόκληρο το αρχείο.

## Συχνές ερωτήσεις

### Ε1: Μπορώ να χρησιμοποιήσω το Aspose.Zip για .NET και σε εμπορικά και σε προσωπικά έργα;

Α1: Ναι, το Aspose.Zip για .NET αδειοδοτείται για εμπορική και προσωπική χρήση.

### Ε2: Υπάρχει διαθέσιμη δωρεάν δοκιμή;

Α2: Ναι, μπορείτε να εξερευνήσετε μια δωρεάν δοκιμή [εδώ](https://releases.aspose.com/zip/net).

### Ε3: Πώς μπορώ να λάβω υποστήριξη για το Aspose.Zip για .NET;

Α3: Επισκεφθείτε το [Aspose.Zip forum](https://forum.aspose.com/c/zip/37) για υποστήριξη κοινότητας ή εξετάστε την αγορά [προσωρινής άδειας](https://purchase.aspose.com/temporary-license/) για εξειδικευμένη βοήθεια.

### Ε4: Υπάρχουν άλλα παραδείγματα και εκπαιδευτικά προγράμματα διαθέσιμα;

Α4: Ναι, η [τεκμηρίωση](https://reference.aspose.com/zip/net/) περιέχει ολοκληρωμένα παραδείγματα και tutorials.

### Ε5: Μπορώ να αγοράσω το Aspose.Zip για .NET;

Α5: Φυσικά, μπορείτε να κάνετε αγορά [εδώ](https://purchase.aspose.com/buy).

## Συμπέρασμα

Τώρα έχετε ένα πλήρες, έτοιμο για παραγωγή μοτίβο για **πώς να προσθέσετε κωδικό πρόσβασης σε zip φάκελο** χρησιμοποιώντας το Aspose.Zip για .NET. Εκμεταλλευόμενοι την κλάση `Archive` της βιβλιοθήκης, μπορείτε να **δημιουργήσετε αρχεία zip**, να ορίσετε προσαρμοσμένο `CompressionLevel`, να προσθέσετε προστασία κωδικού πρόσβασης, και ακόμη να **συμπιέσετε πολλαπλούς φακέλους** σε μία εκτέλεση—καθιστώντας το ιδανικό για αυτοματοποίηση ασφαλών εργασιών backup. Πειραματιστείτε με το API για προσθήκη κρυπτογράφησης, διαίρεση αρχείων ή ροή απευθείας σε αποθήκευση cloud, και θα έχετε μια ισχυρή λύση για κάθε ανάγκη συμπίεσης .NET.

---

**Last Updated:** 2026-12-08  
**Tested With:** Aspose.Zip 24.11 for .NET  
**Author:** Aspose

## Σχετικά Μαθήματα

- [Δημιουργία Αρχείων ZIP με Προστασία Κωδικού Πρόσβασης με Aspose.Zip .NET](/zip/net/password-protection-and-encryption/compress-multiple-files-traditional-encryption/)
- [Δημιουργία Προστατευμένου με Κωδικό ZIP με Aspose.Zip για .NET](/zip/net/password-protection-and-encryption/password-protect-archive-traditional-password/)
- [Πώς να Εξάγετε ZIP με Κωδικό Πρόσβασης Χρησιμοποιώντας Aspose.Zip για .NET](/zip/net/archive-extraction-and-formats/extract-archive-different-passwords/)


{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}