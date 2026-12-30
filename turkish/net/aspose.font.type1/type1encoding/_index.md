---
title: "Sınıf Type1Encoding"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Type1.Type1Encoding sınıfı. Type1 Font kodlamasını temsil eder."
type: docs
weight: 1490
url: /tr/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Type1 Font kodlamasını temsil eder.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Gid'yi unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizinidir, ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir. |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametreli çözümleme yöntemi. Type1 Font türü için desteklenmez. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Glifi kodlar. TTF Fontları için karakter kodu unicode'dur. Type1 Font türleri için desteklenmez. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | İsim ile karakter kodu kodlama haritasını döndürür. Not: Karakter kodu unicode değildir. Karakter kodu, Yazı Tipi kodlamasındaki "tablo" içinde bir karakter indeksidir. |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Gid'yi Unicode'a çözer. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizinidir, ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir. |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Unicode için GlyphId döndürür. Font unicode için glif içermiyorsa notdef döndürür. Glif kimliği, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: Type1'in kimliği bir glif adıdır, ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) sınıfının bir örneğidir. TTF'nin kimliği bir int dizinidir, ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) sınıfının bir örneğidir. |

### Ayrıca Bakınız

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


