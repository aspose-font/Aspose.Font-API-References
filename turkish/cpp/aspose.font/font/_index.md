---
title: "Aspose::Font::Font class"
linktitle: "Font"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Font class. C++'da temel Font sınıfını temsil eder."
type: docs
weight: 400
url: /tr/cpp/aspose.font/font/
---
## Font class


Temel [Font](./) sınıfını temsil eder.

```cpp
class Font : public virtual Aspose::Font::IFont,
             public Aspose::Font::Glyphs::IGlyphAccessor,
             public Aspose::Font::IFontSaver,
             public Aspose::Font::Licensing::IVentureLicenseTarget
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [Convert](./convert/)(Aspose::Font::FontType) | [Font](./) öğesini başka bir formata dönüştürür. |
| virtual [Convert](./convert/)(Aspose::Font::FontType, System::SharedPtr\<Conversion::ConversionOptions\>) | Yazı tipini belirtilen dönüşüm seçeneklerini kullanarak başka bir formata dönüştürür. |
| virtual [get_Encoding](./get_encoding/)() | [Font](./) kodlamasını alır. |
| virtual [get_FontDefinition](./get_fontdefinition/)() | [Font](./) tanımını alır. |
| virtual [get_FontFamily](./get_fontfamily/)() | [Font](./) ailesini alır veya ayarlar. |
| virtual [get_FontName](./get_fontname/)() | [Font](./) yüz adını alır veya ayarlar. |
| virtual [get_FontNames](./get_fontnames/)() | [Font](./) adlarını alır. |
| [get_FontSaver](./get_fontsaver/)() override | [Font](./) kaydetme işlevselliğini alır. |
| virtual [get_FontStyle](./get_fontstyle/)() | [Font](./) stilini alır. Bu, genelleştirilmiş bir türde hesaplanan ve temsil edilen bir değerdir. |
|  | virtual [get_FontType](./get_fonttype/)() | [Font](./) tipini alır. |

. |
| [get_GlyphAccessor](./get_glyphaccessor/)() override | [Font](./) glif erişicisi. Glifleri ve glif tanımlayıcılarını alır. |
| virtual [get_GlyphIdType](./get_glyphidtype/)() | Glif kimliği türü belirtimi. 'bytes[]' gerçek türünü bilmesi gereken tüketiciler için. |
| virtual [get_Metrics](./get_metrics/)() | [Font](./) metriklerini alır. |
| virtual [get_NumGlyphs](./get_numglyphs/)() | [Font](./) içindeki glif sayısını alır. |
| virtual [get_PostscriptNames](./get_postscriptnames/)() | Postscript [Font](./) adlarını alır. |
| virtual [get_Style](./get_style/)() | [Font](./) stilini alır veya ayarlar. Bu, [Font](./) dosyası tarafından sağlanan ham bir dize değeridir. |
| virtual [GetAllGlyphIds](./getallglyphids/)() | Mevcut [Font](./) içinde bulunan tüm glif kimliklerini döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
| virtual [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) | Glif kimliğiyle glifi döndürür. Glif kimliği, glif için benzersiz bir sayıdır ve yazı tipi türüne bağlıdır. GlyphId - türetilmiş nesne. Örneğin: [Type1](../../aspose.font.type1/)'in kimliği bir glif adıdır ve ([GlyphStringId](../)) sınıfının bir örneğidir. TTF'nin kimliği bir int indeksidir ve ([GlyphUInt32Id](../)) sınıfının bir örneğidir. |
| [GetGlyphsForText](./getglyphsfortext/)(const System::String\&) override | Metin için glif temsillerini alır. |
| static [Open](./open/)(const System::SharedPtr\<Aspose::Font::Sources::FontDefinition\>\&) | Bir fontu, FontDefinition nesnesi kullanarak açar. |
| static [Open](./open/)(Aspose::Font::FontType, const System::SharedPtr\<Sources::StreamSource\>\&) | Bir fontu, font tipi ve akış kaynağı kullanarak açar. |
| static [Open](./open/)(Aspose::Font::FontType, const System::String\&) | Bir fontu, font tipi ve font dosya adı kullanarak açar. |
| static [Open](./open/)(Aspose::Font::FontType, const System::ArrayPtr\<uint8_t\>\&) | Bir fontu, font tipi ve font veri bayt dizisi kullanarak açar. |
| [Save](./save/)(const System::SharedPtr\<System::IO::Stream\>\&) override | [Font](./) öğesini orijinal formatta kaydeder. |
| [Save](./save/)(const System::String\&) override | [Font](./) öğesini orijinal formatta kaydeder. |
| [SaveToFormat](./savetoformat/)(const System::SharedPtr\<System::IO::Stream\>\&, FontSavingFormats) override | Belirtilen formatta [Font](./) kaydeder. |
| virtual [set_FontFamily](./set_fontfamily/)(System::String) | [Font](./) ailesini alır veya ayarlar. |
| virtual [set_FontName](./set_fontname/)(System::String) | [Font](./) yüz adını alır veya ayarlar. |
| virtual [set_Style](./set_style/)(System::String) | [Font](./) stilini alır veya ayarlar. Bu, [Font](./) dosyası tarafından sağlanan ham bir dize değeridir. |
## Ayrıca Bakınız

* Class [IFont](../ifont/)
* Class [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* Class [IFontSaver](../ifontsaver/)
* Class [IVentureLicenseTarget](../../aspose.font.licensing/iventurelicensetarget/)
* Namespace [Aspose::Font](../)
* Library [Aspose.Font for C++](../../)
