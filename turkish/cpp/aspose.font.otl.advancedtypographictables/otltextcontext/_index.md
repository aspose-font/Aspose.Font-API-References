---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext sınıfı"
linktitle: "OtlTextContext"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext sınıfı. C++'da OpenType Layout işleme bağlamında metin için bağlamı temsil eder."
type: docs
weight: 1200
url: /tr/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


OpenType Layout işleme bağlamında metin için bağlamı temsil eder.

```cpp
class OtlTextContext : public System::Object
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Girdi metni Bidi analizinin sonuçlarını tutmak için tasarlanmıştır. |
| [get_CurrentFeature](./get_currentfeature/)() const | Şu anda fonta uygulanan özellik hakkında referans. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Mevcut OpenType Layout bağlamının sahibi olan fontu döndürür. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Bu değişken, herhangi bir GPOS aramasının bir kerede herhangi bir glife uygulanması durumunda ayarlanmalıdır. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | İşaret glifinin genişlik hesabı için durumu ayarlar. Eğer doğru ise işaretin genişliği 0 olarak kabul edilir, aksi takdirde glifin ilerletilmiş genişliği kullanılmalıdır. Konumlandırma aramaları için işaretin genişliğinin 0 olarak kabul edilmesi, Arapça ve Süryanice diller için anlamlı olabilir. |
| [get_IsOtlFont](./get_isotlfont/)() const | Bağlamın metni için [Otl](../../aspose.font.otl/) desteğinin sağlanıp sağlanamayacağını algılar. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Girdi metnini döndürür. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Şu anda fonta uygulanan özellik hakkında referans. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Bu değişken, herhangi bir GPOS aramasının bir kerede herhangi bir glife uygulanması durumunda ayarlanmalıdır. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | IsMarksWithZero değişkenini ayarlar. |
## Ayrıca Bakınız

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
