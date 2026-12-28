---
title: "Aspose::Font::Ttf::TtfEncoding sınıfı"
linktitle: "TtfEncoding"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Ttf::TtfEncoding sınıfı. C++'ta TTF Yazı Tipi kodlamasını temsil eder."
type: docs
weight: 400
url: /tr/cpp/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class


TTF [Font](../../aspose.font/font/) kodlamasını temsil eder.

```cpp
class TtfEncoding : public Aspose::Font::IFontEncoding
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | TTF [Font](../../aspose.font/font/)'in DecodeToGlyphId uygulaması unicode tablosunu bulur ve unicode karakteri için glif kimliğini döndürür. Glif kimliği, yazı tipi türüne bağlı olan bir glif için benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Parametrik sürüm, belirli bir CMap tablosu (unicode değil) kullanılmasına izin verir. |
| [Encode](./encode/)(uint32_t, uint32_t) override | Glifi kodlar. TTF Yazı Tipleri için karakter kodu unicode'dir. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Glif kimliğini unicode'a çözer. Glif kimliği, yazı tipi türüne bağlı olan bir glif için benzersiz bir sayıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Bir unicode değerini çözer ve glif kimliğini döndürür. |
## Ayrıca Bakınız

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Namespace [Aspose::Font::Ttf](../)
* Library [Aspose.Font for C++](../../)
