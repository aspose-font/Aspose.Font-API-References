---
title: "Aspose::Font::TtfHelpers::IFontCharactersMerger class"
linktitle: "IFontCharactersMerger"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::TtfHelpers::IFontCharactersMerger sınıfı. TrueType yazı tiplerini birleştirmek için yardımcı işlevselliği bildirir. parametre olarak verilen font1 yazı tipi birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi son birleştirilmiş yazı tipine ilişkin birçok özelliğin C++'ta bu birincil yazı tipinden alınacağı anlamına gelir."
type: docs
weight: 200
url: /tr/cpp/aspose.font.ttfhelpers/ifontcharactersmerger/
---
## IFontCharactersMerger class


TrueType yazı tiplerini birleştirmek için yardımcı işlevselliği bildirir. [Font](../../aspose.font/font/) parametre olarak verilen font1 birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi son birleştirilmiş yazı tipine ilişkin birçok özelliğin bu birincil yazı tipinden alınacağı anlamına gelir.

```cpp
class IFontCharactersMerger : public virtual System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Geçirilen glif listelerine göre yazı tiplerini birleştirir. Geçirilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile birlikte sonuçta oluşan yeni yazı tipine ekler. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Geçilen karakter kodu listelerine göre fontları birleştirir. İstenen sonuç fontunu oluşturmak için, sonuç fontuna dahil etmek istediğiniz orijinal fontların sembol kodlarını sadece geçirin. Geçilen kodlarla ilişkili [Glyphs](../../aspose.font.glyphs/) otomatik olarak bulunacaktır. Örneğin, sonuç fontuna ilk fonttan A ve B harflerine, ikinci fonttan C ve D harflerine ait glifleri dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Bu yöntem sürümü, sonuç fontundaki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glif kodunun orijinal fontta bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç fontunda ilgili glif tanımlayıcısı ile ilişkilendirilmesidir. Bu nedenle, dictionary parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, sadece glif tanımlayıcısının orijinal fonttan alınması ve ardından sonuç fontunda ilgili kodla bağlanmasıdır. Bu, birinci fonttaki bazı kodların ikinci fonttaki aynı kodlarla çakışması durumunda yardımcı olabilir. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::TtfHelpers](../)
* Library [Aspose.Font for C++](../../)
