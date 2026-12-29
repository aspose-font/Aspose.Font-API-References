---
title: "IMorseEncoder.Encode"
second_title: "Aspose.Font for .NET API Referansı"
description: "IMorseEncoder yöntemi. Metni Morse kodu ile kodlar"
type: docs
weight: 10
url: /tr/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Metni Morse kodu ile kodlar.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Kodlanmış metin, ör. girdi metni "SOS" için "... --- ..."

### Ayrıca Bakınız

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Metni Morse kodu ile kodlar. Girdi metninin alfabesini hesaplamak için sezgisel analiz kullanılır. Alfabe ilk kelimeye göre seçilir.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Kodlanmış metin, ör. girdi metni "SOS" için "... --- ..."

### Ayrıca Bakınız

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


