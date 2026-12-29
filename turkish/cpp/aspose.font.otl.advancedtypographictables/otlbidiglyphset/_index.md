---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet sınıfı"
linktitle: "OtlBiDiGlyphSet"
second_title: "Aspose.Font C++ için"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet sınıfı. C++ içinde tek bir metin yönüne sahip glyph dizisi üzerinde referans olarak kullanılmak üzere tasarlanmıştır."
type: docs
weight: 600
url: /tr/cpp/aspose.font.otl.advancedtypographictables/otlbidiglyphset/
---
## OtlBiDiGlyphSet class


Tek bir metin yönüne sahip glif dizisi için referans olarak kullanılmak üzere tasarlanmıştır.

```cpp
class OtlBiDiGlyphSet : public Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence
```

## Yöntemler

| Yöntem | Açıklama |
| --- | --- |
| [get_Direction](./get_direction/)() |  |
| [get_FeaturesFilter](./get_featuresfilter/)() const |  |
| [get_GlyphCount](./get_glyphcount/)() override | Tüm glyph'ların sayısı. |
| [get_Glyphs](./get_glyphs/)() override | Tüm glyph'ların koleksiyonunu alır. |
| [get_Level](./get_level/)() |  |
| [get_OriginalSlice](./get_originalslice/)() const |  |
| [get_OriginalTextUnit](./get_originaltextunit/)() const |  |
| [get_OtlContext](./get_otlcontext/)() const |  |
| [get_ReorderedText](./get_reorderedtext/)() const |  |
| [get_ReorderedTextUnit](./get_reorderedtextunit/)() const |  |
| [get_Script](./get_script/)() const |  |
| [get_ScriptType](./get_scripttype/)() const |  |
| [get_SupportedByOTL](./get_supportedbyotl/)() |  |
| [GetGlyph](./getglyph/)(int32_t) | Index konumundaki glyph için bağlamı alır. |
| [idx_get](./idx_get/)(int32_t) override | Belirtilen indekste [OtlContextGlyphData](../otlcontextglyphdata/) alır. |
| [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Belirtilen indeksteki [OtlContextGlyphData](../otlcontextglyphdata/) ayarlar. |
| [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) override | Belirtilen indekste [OtlContextGlyphData](../otlcontextglyphdata/) tipinde öğeler koleksiyonunu ekler. |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [RemoveAt](./removeat/)(int32_t) override | Belirtilen indeksteki glifi kaldırır. |
| [SetOriginalSlice](./setoriginalslice/)(const System::SharedPtr\<GlyphSetSlice\>\&) |  |
| [SetOriginalTextUnit](./setoriginaltextunit/)(const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SetOtlContext](./setotlcontext/)(const System::SharedPtr\<OtlTextContext\>\&) |  |
| [SetReordedredText](./setreordedredtext/)(const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SwapGlyphs](./swapglyphs/)(int32_t, int32_t) | Glif bağlamlarını değiştirir. |
| [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Belirtilen indeksteki glif bağlamı verilerini günceller. |
## Ayrıca Bakınız

* Class [IOtlGlyphSequence](../iotlglyphsequence/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
