---
title: "Sınıf CffEncoding"
second_title: "Aspose.Font for .NET API Referansı"
description: "Aspose.Font.Cff.CffEncoding sınıfı. CFF Yazı Tipi kodlamasını temsil eder."
type: docs
weight: 20
url: /tr/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

CFF Yazı Tipi kodlamasını temsil eder.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Geçilen charCode için Gid alır. Bu yöntem CFF CIDFonts için tasarlanmıştır; burada charCode geçerli bir CID değeri olmalıdır. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. CFF Yazı Tipi glyph id, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Parametreli çözümleme yöntemi. CFF Yazı Tipi türü için desteklenmez. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Glifi kodlar. CFF Yazı Tipi türleri için desteklenmez. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | İsim ile karakter kodu kodlama haritasını döndürür. Not: karakter kodu unicode değildir. Karakter kodu, Yazı Tipi kodlamasındaki "tablo" içinde bir karakter indeksidir. |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | İsim ile karakter kodu kodlama haritasını döndürür. Not: Karakter kodu unicode değildir. Karakter kodu, Yazı Tipi kodlamasındaki "tablo" içinde bir karakter indeksidir. |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | İsim ile karakter kodu kodlama haritasını döndürür. Not: Karakter kodu unicode değildir. Karakter kodu, Yazı Tipi kodlamasındaki "tablo" içinde bir karakter indeksidir. |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Belirtilen SID için ismi alır. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Gid'yi unicode'a çözer. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. CFF Yazı Tipi glyph id, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Bir unicode'ı çözer ve glyph id döndürür. Glyph id, bir glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. CFF Yazı Tipi glyph id, ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) sınıfının bir örneği veya ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) sınıfının bir örneği olabilir. |

### Ayrıca Bakınız

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


