---
title: "فئة Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet"
linktitle: "OtlBiDiGlyphSet"
second_title: "Aspose.Font لـ C++"
description: "فئة Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet. صُممت للاستخدام كمرجع لتسلسل الرموز التي لها اتجاه نص واحد في C++."
type: docs
weight: 600
url: /ar/cpp/aspose.font.otl.advancedtypographictables/otlbidiglyphset/
---
## OtlBiDiGlyphSet class


مصمم للاستخدام كمرجع لتسلسل glyphs ذات اتجاه نص واحد.

```cpp
class OtlBiDiGlyphSet : public Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence
```

## الطرق

| طريقة | الوصف |
| --- | --- |
| [get_Direction](./get_direction/)() |  |
| [get_FeaturesFilter](./get_featuresfilter/)() const |  |
| [get_GlyphCount](./get_glyphcount/)() override | عدد جميع الرموز. |
| [get_Glyphs](./get_glyphs/)() override | يحصل على مجموعة جميع الرموز. |
| [get_Level](./get_level/)() |  |
| [get_OriginalSlice](./get_originalslice/)() const |  |
| [get_OriginalTextUnit](./get_originaltextunit/)() const |  |
| [get_OtlContext](./get_otlcontext/)() const |  |
| [get_ReorderedText](./get_reorderedtext/)() const |  |
| [get_ReorderedTextUnit](./get_reorderedtextunit/)() const |  |
| [get_Script](./get_script/)() const |  |
| [get_ScriptType](./get_scripttype/)() const |  |
| [get_SupportedByOTL](./get_supportedbyotl/)() |  |
| [GetGlyph](./getglyph/)(int32_t) | يحصل على السياق للرمز في الموضع Index. |
| [idx_get](./idx_get/)(int32_t) override | يحصل على [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | يضبط [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) override | يدرج مجموعة من العناصر من نوع [OtlContextGlyphData](../otlcontextglyphdata/) في الفهرس المحدد. |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [RemoveAt](./removeat/)(int32_t) override | يزيل الرمز في الفهرس المحدد. |
| [SetOriginalSlice](./setoriginalslice/)(const System::SharedPtr\<GlyphSetSlice\>\&) |  |
| [SetOriginalTextUnit](./setoriginaltextunit/)(const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SetOtlContext](./setotlcontext/)(const System::SharedPtr\<OtlTextContext\>\&) |  |
| [SetReordedredText](./setreordedredtext/)(const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SwapGlyphs](./swapglyphs/)(int32_t, int32_t) | يبدل سياقات الرموز. |
| [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | يحدّث بيانات سياق الرمز في الفهرس المحدد. |
## انظر أيضًا

* Class [IOtlGlyphSequence](../iotlglyphsequence/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
