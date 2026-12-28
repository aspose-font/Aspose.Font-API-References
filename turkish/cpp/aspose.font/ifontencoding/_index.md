---
title: "Aspose::Font::IFontEncoding class"
linktitle: "IFontEncoding"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::IFontEncoding class. C++'da Font kodlaması için bir arayüz tanımlar."
type: docs
weight: 1400
url: /tr/cpp/aspose.font/ifontencoding/
---
## IFontEncoding class


[Font](../font/) kodlaması için bir arayüz tanımlar.

```cpp
class IFontEncoding : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [DecodeToGid](./decodetogid/)(uint32_t) | Bir karakter kodunu çözer ve glif kimliğini döndürür. Glif kimliği, font türüne bağlı benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. Not: karakter kodu mutlaka unicode olmak zorunda değildir. Karakter kodu, [Font](../font/) kodlamasındaki "tablo" içinde bir karakter indeksidir. |
| virtual [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) | Parametreli çözümleme yöntemi. |
| virtual [Encode](./encode/)(uint32_t, uint32_t) | Glifi kodlar. TTF Yazı Tipleri için charCode unicode'dur. |
| virtual [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Gid'yi unicode'a çözer. Glif kimliği, font türüne bağlı benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
| virtual [UnicodeToGid](./unicodetogid/)(uint32_t) | Unicode'ı çözer ve glif kimliğini döndürür. Glif kimliği, font türüne bağlı benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
