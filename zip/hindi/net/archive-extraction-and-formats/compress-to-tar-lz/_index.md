---
date: 2026-12-14
description: Aspose.Zip for .NET API का उपयोग करके tar आर्काइव में फ़ाइलें जोड़ना
  और tar.lz फ़ाइल बनाना सीखें, जिसमें एकल‑फ़ाइल और बहु‑फ़ाइल परिदृश्य स्पष्ट उदाहरणों
  के साथ कवर किए गए हैं।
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
linktitle: TarLz में संपीड़न
og_description: Aspose.Zip for .NET का उपयोग करके tar आर्काइव में फ़ाइलें जोड़ना और
  tar.lz आर्काइव उत्पन्न करना सीखें। यह गाइड एकल‑फ़ाइल और बहु‑फ़ाइल उदाहरण, पूर्वापेक्षाएँ,
  और समस्या निवारण टिप्स दिखाता है।
og_image_alt: 'Aspose.Zip tutorial: creating tar.lz archives in .NET'
og_title: Aspose.Zip for .NET के साथ tar आर्काइव में फ़ाइलें जोड़ें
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
title: Aspose.Zip for .NET के साथ tar आर्काइव में फ़ाइलें जोड़ें
url: /hi/net/archive-extraction-and-formats/compress-to-tar-lz/
weight: 13
---

{{< blocks/products/pf/main-wrap-class >}}
{{< blocks/products/pf/main-container >}}
{{< blocks/products/pf/tutorial-page-section >}}

# Aspose.Zip for .NET के साथ टार आर्काइव में फ़ाइलें जोड़ें

आधुनिक .NET विकास में, आपको अक्सर **टार आर्काइव में फ़ाइलें जोड़ने** और इसे संपीड़ित करने की आवश्यकता होती है ताकि परिनियोजन आकार और नेटवर्क ट्रांसफ़र समय कम हो सके। चाहे आप बैकअप तैयार कर रहे हों, क्लाउड अपलोड के लिए संसाधनों को बंडल कर रहे हों, या वितरण पैकेज बना रहे हों, एक tar.lz आर्काइव दोनों की बेहतरी देता है: सरल फ़ाइल समूह बनाना और उच्च‑अनुपात LZ संपीड़न। यह ट्यूटोरियल आपको Aspose.Zip for .NET का उपयोग करके एक साफ़, प्रोडक्शन‑रेडी इम्प्लीमेंटेशन के माध्यम से ले जाता है।

## त्वरित उत्तर
- **मैं कौनसी लाइब्रेरी उपयोग करूँ?** Aspose.Zip for .NET.  
- **इम्प्लीमेंटेशन में कितना समय लगेगा?** बुनियादी उदाहरण के लिए लगभग 5‑10 मिनट।  
- **क्या मुझे लाइसेंस चाहिए?** परीक्षण के लिए एक फ्री ट्रायल काम करता है; प्रोडक्शन के लिए एक कमर्शियल लाइसेंस आवश्यक है।  
- **कौनसे .NET संस्करण समर्थित हैं?** .NET Framework 4.5+, .NET Core 3.1+, .NET 5/6/7.  
- **क्या मैं एक साथ कई फ़ाइलें संपीड़ित कर सकता हूँ?** हाँ – सहेजने से पहले अधिक एंट्री जोड़ें।

## Aspose.Zip for .NET का उपयोग करके टार आर्काइव में फ़ाइलें कैसे जोड़ें?
अपने स्रोत फ़ाइलों को लोड करें, एक `TarArchive` इंस्टेंस बनाएं, प्रत्येक फ़ाइल को `CreateEntry` से जोड़ें, और `SaveLzipped` को कॉल करके समाप्त करें। `TarArchive` क्लास एक TAR कंटेनर का प्रतिनिधित्व करती है जो कई फ़ाइलें रख सकता है। `CreateEntry` मेथड आर्काइव में एक फ़ाइल एंट्री जोड़ता है। लाइब्रेरी TAR संरचना बनाती है और आंतरिक रूप से LZMA संपीड़न लागू करती है, जिससे कुछ ही कोड लाइनों में एक `*.tar.lz` फ़ाइल मिलती है। यह Windows, Linux, और macOS पर बिना किसी नेटिव डिपेंडेंसी के लगातार काम करता है।

## tar.lz संपीड़न क्या है?
`tar.lz` एक TAR आर्काइव है जिसे LZMA एल्गोरिदम (अक्सर सिर्फ **LZ** कहा जाता है) का उपयोग करके संपीड़ित किया गया है। यह TAR की फ़ाइल‑समूह की सरलता को LZ के उच्च संपीड़न अनुपात के साथ मिलाता है, जिससे यह बैकअप फ़ाइलों, पैकेज वितरण, या किसी भी ऐसी स्थिति के लिए आदर्श बन जाता है जहाँ बैंडविड्थ महत्वपूर्ण है।

## Aspose.Zip for .NET का उपयोग क्यों करें?
Aspose.Zip एक शुद्ध‑मैनेज्ड, क्रॉस‑प्लेटफ़ॉर्म समाधान प्रदान करता है जो बाहरी टूल्स के बिना TAR, ZIP, और LZ‑आधारित आर्काइव बनाता है, **35+ आर्काइव फ़ॉर्मेट** का समर्थन करता है, और बड़े फ़ाइलों पर **30 % बेहतर संपीड़न** प्रदान करता है। लाइब्रेरी मजबूत त्रुटि हैंडलिंग के लिए विस्तृत एक्सेप्शन भी देती है, .NET लॉगिंग फ्रेमवर्क के साथ सहजता से एकीकृत होती है, और दीर्घकालिक ऑपरेशनों के लिए प्रोग्रेस इवेंट्स प्रदान करती है।

## आवश्यकताएँ
- **Aspose.Zip for .NET** लाइब्रेरी – इसे [Aspose.Zip .NET download page](https://releases.aspose.com/zip/net/) से डाउनलोड करें।  
- एक फ़ोल्डर जिसमें आप आर्काइव करना चाहते हैं फ़ाइलें हों। इस फ़ोल्डर का पथ `dataDir` वेरिएबल में संग्रहीत होगा (आप इसे Step 3 में सेट करेंगे)।

## नेमस्पेस आयात करें
आवश्यक नेमस्पेस जोड़ें ताकि कंपाइलर को पता चले कि हम जिन क्लासों का उपयोग करेंगे वे कहाँ स्थित हैं।

```csharp
using System;
using Aspose.Zip.Tar;
```

## tar.lz आर्काइव कैसे बनाएं – चरण‑दर‑चरण मार्गदर्शिका

### चरण 1: एकल फ़ाइल संपीड़ित करें
`TarArchive` क्लास Aspose.Zip का टॉप‑लेवल ऑब्जेक्ट है जो मेमोरी में एकल TAR फ़ाइल का प्रतिनिधित्व करता है।  

**व्याख्या**

- `new TarArchive()` एक खाली TAR कंटेनर बनाता है।  
- `CreateEntry` आपके `dataDir` से फ़ाइल `alice29.txt` जोड़ता है।  
- `SaveLzipped` आर्काइव को डिस्क पर लिखता है और LZ संपीड़न लागू करता है, जिससे `archive.tar.lz` बनता है।

```csharp
//ExStart: CompressSingleFile
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### चरण 2: एक ही आर्काइव में कई फ़ाइलें संपीड़ित करें
`CreateEntry` आर्काइव में एक नई फ़ाइल एंट्री जोड़ता है। आप इसे कई बार कॉल करके जितनी फ़ाइलें चाहें बंडल कर सकते हैं।  

**व्याख्या**

- कोड Step 1 के समान पैटर्न का अनुसरण करता है, लेकिन एक दूसरा एंट्री (`lcet10.txt`) जोड़ता है।  
- आप आवश्यकतानुसार `CreateEntry` को कई बार दोहरा सकते हैं; लाइब्रेरी स्वचालित रूप से आंतरिक TAR संरचना को बनाए रखती है।

```csharp
//ExStart: CompressMultipleFiles
using (TarArchive archive = new TarArchive())
{
    archive.CreateEntry("alice29.txt", dataDir + "alice29.txt");
    archive.CreateEntry("lcet10.txt", dataDir + "lcet10.txt");
    archive.SaveLzipped(dataDir + "archive.tar.lz");
}
```

### चरण 3: अपने दस्तावेज़ डायरेक्टरी निर्दिष्ट करें
`dataDir` को एक पूर्ण‑योग्य फ़ोल्डर पाथ पर सेट करें, उदाहरण के लिए, `@"C:\\MyFiles\\"`। डायरेक्टरी को वेरिएबल में रखने से कोड पुन: उपयोग योग्य और रखरखाव में आसान बनता है।

```csharp
string dataDir = "Your Document Directory";
```

## Aspose.Zip for .NET के साथ tar.lz फ़ाइलें कैसे संपीड़ित करें?
`TarArchive` को इंस्टैंशिएट करें, प्रत्येक स्रोत फ़ाइल को `CreateEntry` से जोड़ें, फिर `SaveLzipped` को कॉल करें। API स्ट्रीम बफ़रिंग और LZMA संपीड़न को संभालता है, इसलिए आप बिना मध्यवर्ती फ़ाइलें डिस्क पर लिखे एक कॉम्पैक्ट `*.tar.lz` फ़ाइल प्राप्त करते हैं।

## Aspose.Zip for .NET का उपयोग करके tar.lz आर्काइव कैसे बनाएं?
`TarArchive` ऑब्जेक्ट बनाएं, इच्छित फ़ाइलों को `CreateEntry` के माध्यम से उसमें फ़ीड करें, और अंत में `SaveLzipped` को कॉल करें। यह मेथड संपीड़ित आर्काइव को सीधे लक्ष्य स्थान पर लिखता है, **2 GB** तक के आर्काइव का समर्थन करता है बिना पूरी सामग्री को मेमोरी में लोड किए।

## सामान्य समस्याएँ एवं ट्रबलशूटिंग
| लक्षण | संभावित कारण | समाधान |
|---------|--------------|-----|
| `FileNotFoundException` नमूना चलाते समय | `dataDir` एक गैर‑मौजूद फ़ोल्डर की ओर इशारा कर रहा है या फ़ाइल नाम गलत लिखा गया है | पथ और फ़ाइल नामों की जाँच करें; सुरक्षा के लिए `Path.Combine` का उपयोग करें। |
| आउटपुट फ़ाइल **0 KB** है | `archive.SaveLzipped` को किसी भी एंट्री जोड़ने से पहले कॉल किया गया था | सुनिश्चित करें कि कम से कम एक `CreateEntry` कॉल `SaveLzipped` से पहले हो। |
| संपीड़न धीमा लग रहा है | डिफ़ॉल्ट बफ़र आकार के साथ बड़ी फ़ाइलें | यदि प्रदर्शन महत्वपूर्ण है तो फ़ाइलों को हिस्सों में प्रोसेस करने या असिंक्रोनस I/O उपयोग करने पर विचार करें। |

## अक्सर पूछे जाने वाले प्रश्न

**Q:** क्या मैं Aspose.Zip for .NET का उपयोग करके किसी भी आकार की फ़ाइलें संपीड़ित कर सकता हूँ?  
A: हाँ, लाइब्रेरी छोटे और बहुत बड़ी फ़ाइलों दोनों को संभालती है; यह **2 GB** तक के आर्काइव को पूरी आर्काइव को मेमोरी में लोड किए बिना प्रोसेस कर सकती है।

**Q:** क्या कोड नवीनतम Aspose.Zip रिलीज़ के साथ संगत है?  
A: यह नमूना वर्तमान संस्करण को लक्षित करता है; बग फिक्स और नई सुविधाओं के लिए हमेशा NuGet पैकेज को अद्यतन रखें।

**Q:** क्या लाइसेंसिंग संबंधी विचार हैं?  
A: प्रोडक्शन उपयोग के लिए एक कमर्शियल लाइसेंस आवश्यक है। लाइसेंसिंग विवरण के लिए [Aspose वेबसाइट](https://purchase.aspose.com/buy) देखें।

**Q:** क्या मैं इसे एक कमर्शियल प्रोजेक्ट में उपयोग कर सकता हूँ?  
A: बिल्कुल – एक वैध लाइसेंस मिलने पर आप लाइब्रेरी को किसी भी कमर्शियल एप्लिकेशन में एम्बेड कर सकते हैं।

**Q:** यदि मुझे समस्याएँ आती हैं तो मैं मदद कहाँ से प्राप्त कर सकता हूँ?  
A: समुदाय समर्थन और आधिकारिक सहायता के लिए [Aspose.Zip फोरम](https://forum.aspose.com/c/zip/37) पर जाएँ।

---

**अंतिम अपडेट:** 2026-12-14  
**परीक्षित संस्करण:** Aspose.Zip for .NET (latest release)  
**लेखक:** Aspose  

---



## संबंधित ट्यूटोरियल

- [Aspose.Zip for .NET के साथ टार आर्काइव बनाएं और फ़ाइलें जोड़ें](/zip/net/archive-extraction-and-formats/compress-to-tar-gz/)
- [Aspose.Zip for .NET के साथ टार को संपीड़ित करें और TarBz2 बनाएं](/zip/net/archive-extraction-and-formats/compress-to-tar-bz2/)
- [Aspose.Zip के साथ फ़ाइलें टार में जोड़ें और tarxz आर्काइव बनाएं](/zip/net/archive-extraction-and-formats/compress-to-tar-xz/)

{{< /blocks/products/pf/tutorial-page-section >}}

{{< /blocks/products/pf/main-container >}}
{{< /blocks/products/pf/main-wrap-class >}}

{{< blocks/products/products-backtop-button >}}