---
title: "Класс Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet"
linktitle: "OtlBiDiGlyphSet"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet. Предназначен для использования в качестве ссылки на последовательность глифов с единой направленностью текста в C++."
type: docs
weight: 600
url: /ru/cpp/aspose.font.otl.advancedtypographictables/otlbidiglyphset/
---
## OtlBiDiGlyphSet class


Предназначено для использования в качестве ссылки на последовательность глифов с единой направленностью текста.

```cpp
class OtlBiDiGlyphSet : public Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence
```

## Методы

| Метод | Описание |
| --- | --- |
| [get_Direction](./get_direction/)() |  |
| [get_FeaturesFilter](./get_featuresfilter/)() const |  |
| [get_GlyphCount](./get_glyphcount/)() override | Количество всех глифов. |
| [get_Glyphs](./get_glyphs/)() override | Получает коллекцию всех глифов. |
| [get_Level](./get_level/)() |  |
| [get_OriginalSlice](./get_originalslice/)() const |  |
| [get_OriginalTextUnit](./get_originaltextunit/)() const |  |
| [get_OtlContext](./get_otlcontext/)() const |  |
| [get_ReorderedText](./get_reorderedtext/)() const |  |
| [get_ReorderedTextUnit](./get_reorderedtextunit/)() const |  |
| [get_Script](./get_script/)() const |  |
| [get_ScriptType](./get_scripttype/)() const |  |
| [get_SupportedByOTL](./get_supportedbyotl/)() |  |
| [GetGlyph](./getglyph/)(int32_t) | Получает контекст глифа в позиции Index. |
| [idx_get](./idx_get/)(int32_t) override | Получает [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Устанавливает [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) override | Вставляет коллекцию элементов типа [OtlContextGlyphData](../otlcontextglyphdata/) по указанному индексу. |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [RemoveAt](./removeat/)(int32_t) override | Удаляет глиф по указанному индексу. |
| [SetOriginalSlice](./setoriginalslice/)(const System::SharedPtr\<GlyphSetSlice\>\&) |  |
| [SetOriginalTextUnit](./setoriginaltextunit/)(const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SetOtlContext](./setotlcontext/)(const System::SharedPtr\<OtlTextContext\>\&) |  |
| [SetReordedredText](./setreordedredtext/)(const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SwapGlyphs](./swapglyphs/)(int32_t, int32_t) | Обменивает контексты глифов. |
| [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Обновляет данные контекста глифа по указанному индексу. |
## См. также

* Class [IOtlGlyphSequence](../iotlglyphsequence/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
