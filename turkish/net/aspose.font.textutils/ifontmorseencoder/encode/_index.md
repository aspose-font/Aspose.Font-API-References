---
title: "IFontMorseEncoder.Encode"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontMorseEncoder yöntemi. Metni Morse kodu ile kodlar ve sonucu glif seti (glif tanımlayıcıları) olarak döndürür"
type: docs
weight: 10
url: /tr/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Metni Morse kodu ile kodlar ve sonucu glif kümesi (glif tanımlayıcıları) olarak döndürür.

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| font | IFont | Font, nokta ve tire sembollerine ilişkin glifleri almak için |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Glyphs(glyphId), kodlanmış metne ilişkin, ör. "... --- ..." giriş metni "SOS" için

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Metni Morse kodu ile kodlar ve sonucu glif kümesi (glyphId) olarak döndürür. Girdi metninin alfabesini hesaplamak için sezgisel analiz kullanılır.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| font | IFont | Font, nokta ve tire sembollerine ilişkin glifleri almak için |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Glyphs(glyphId), kodlanmış metne ilişkin, ör. "... --- ..." giriş metni "SOS" için

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Metni Morse kodu ile kodlar ve sonucu PNG formatında çizer.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| font | IFont | Font, nokta ve tire sembollerine ilişkin glifleri almak için |
| fontSize | Double | Yazı tipi boyutu |
| lineSpacingType | LineSpacingType | Satır aralığı tipi. Piksel sayısı ya da yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | Int32 | Satır aralığının değeri |
| maxWidth | Int32 | Görüntü için piksel cinsinden maksimum genişlik |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Metin, Morse kodu ile kodlanmış, PNG-formatında bayt akışı olarak

### Ayrıca Bakınız

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Metni Morse kodu ile kodlar ve sonucu PNG formatında çizer. Girdi metninin alfabesini hesaplamak için sezgisel analiz kullanılır.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| metin | Dize | Morse kodu ile kodlanacak metin |
| font | IFont | Font, nokta ve tire sembollerine ilişkin glifleri almak için |
| fontSize | Double | Yazı tipi boyutu |
| lineSpacingType | LineSpacingType | Satır aralığı tipi. Piksel sayısı ya da yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | Int32 | Satır aralığının değeri |
| maxWidth | Int32 | Görüntü için piksel cinsinden maksimum genişlik |
| inputSeparator | Char | Girdi metninde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Metin, Morse kodu ile kodlanmış, PNG-formatında bayt akışı olarak

### Ayrıca Bakınız

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


