---
title: "IFontMorseDecoder.Decode"
second_title: "Aspose.Font for .NET API Referansı"
description: "IFontMorseDecoder yöntemi. Morse kodunu belirtilen yazı tipinin gliflerine çözer"
type: docs
weight: 10
url: /tr/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Belirtilen fontun gliflerine Morse kodunu çözer.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| morseText | Dize | Morse kodu ile kodlanmış metin, ör. "... --- ..."(SOS) |
| font | IFont | Çözülmüş metinle ilgili gliflerin alınacağı yazı tipi |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Çözülen metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Çözülmüş metinle ilgili glifler (glif tanımlayıcıları)

### Ayrıca Bakınız

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Morse kodunu çözer ve sonucu PNG formatında çizer.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| morseText | Dize | Morse kodu ile kodlanmış metin, ör. "... --- ..."(SOS) |
| font | IFont | Çözülmüş metinle ilgili gliflerin alınacağı yazı tipi |
| fontSize | Double | Yazı tipi boyutu |
| lineSpacingType | LineSpacingType | Satır aralığı tipi. Piksel sayısı ya da yazı tipi yüksekliğinin yüzdesi |
| lineSpacingValue | Int32 | Satır aralığının değeri |
| maxWidth | Int32 | Görüntü için piksel cinsinden maksimum genişlik |
| alfabe | MorseAlphabets | Morse kodunun alfabesi |
| inputSeparator | Char | Kodlanmış metinde kelimeleri ayırmak için kullanılan sembol |
| outputSeparator | Char | Çözülen metinde kelimeleri ayırmak için kullanılan sembol |

### Dönüş Değeri

Çözülmüş metin PNG formatında bayt akışı olarak

### Ayrıca Bakınız

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


