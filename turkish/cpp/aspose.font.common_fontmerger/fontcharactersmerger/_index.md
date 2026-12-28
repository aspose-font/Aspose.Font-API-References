---
title: "Aspose::Font::Common_FontMerger::FontCharactersMerger sınıfı"
linktitle: "FontCharactersMerger"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Common_FontMerger::FontCharactersMerger sınıfı. Farklı tipteki fontları birleştirme işlevselliğini bildirir. Birleştirme işlemi için font çifti gereklidir. Bu çiftten bir font birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi birleştirilmiş fontla ilgili birçok özelliğin bu birincil fonttan alınacağı anlamına gelir. Çiftten diğer font (ikincil) sadece birleştirilmiş font için glifler sağlar C++'ta."
type: docs
weight: 100
url: /tr/cpp/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class


Farklı tipteki fontları birleştirme işlevselliğini bildirir. Birleştirme işlemi için font çifti gereklidir. Bu çiftten bir font birincil olarak kabul edilir. Bu, ölçümler, kodlama yapısı ve diğerleri gibi birleştirilmiş fontla ilgili birçok özelliğin bu birincil fonttan alınacağı anlamına gelir. Çiftten diğer font (ikincil) sadece birleştirilmiş font için glifler sağlar.

```cpp
class FontCharactersMerger : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| virtual [get_PrimaryFont](./get_primaryfont/)() | Birincil fontu alır. |
| virtual [get_SecondaryFont](./get_secondaryfont/)() | İkincil fontu alır. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::ArrayPtr\<System::SharedPtr\<Glyphs::GlyphId\>\>\&, const System::String\&) | Geçilen glif listelerine göre fontları birleştirir. Geçilen her glif için bir karakter kodu arar ve bulunan karakter kodunu ilgili glif ile yeni sonuç fontuna ekler. |
| virtual [MergeFonts](./mergefonts/)(const System::ArrayPtr\<uint32_t\>\&, const System::ArrayPtr\<uint32_t\>\&, const System::String\&) | Geçilen karakter kodu listelerine göre fontları birleştirir. İstenen sonuç fontunu oluşturmak için, sonuç fontuna dahil etmek istediğiniz orijinal fontların sembol kodlarını sadece geçirin. Geçilen kodlarla ilişkili [Glyphs](../../aspose.font.glyphs/) otomatik olarak bulunacaktır. Örneğin, sonuç fontuna ilk fonttan A ve B harflerine, ikinci fonttan C ve D harflerine ait glifleri dahil etmek istiyorsanız, bu yöntemi şu şekilde çağırın: **MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")**. |
| virtual [MergeFonts](./mergefonts/)(const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::SharedPtr\<System::Collections::Generic::IDictionary\<uint32_t, System::SharedPtr\<Glyphs::GlyphId\>\>\>\&, const System::String\&) | Bu yöntem sürümü, sonuç fontundaki glifler için karakter kodlarını açıkça ayarlamak istediğiniz durumlar için tasarlanmıştır. Sağladığınız glif kodunun orijinal fontta bulunması zorunlu değildir. Geçirilen kodun anlamı, sonuç fontunda ilgili glif tanımlayıcısı ile ilişkilendirilmesidir. Bu nedenle, dictionary parametresi[code, glyph ideitifier] ile geçirilen her çiftin işlenme kuralı, sadece glif tanımlayıcısının orijinal fonttan alınması ve ardından sonuç fontunda ilgili kodla bağlanmasıdır. Bu, birinci fonttaki bazı kodların ikinci fonttaki aynı kodlarla çakışması durumunda yardımcı olabilir. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Common_FontMerger](../)
* Library [Aspose.Font for C++](../../)
