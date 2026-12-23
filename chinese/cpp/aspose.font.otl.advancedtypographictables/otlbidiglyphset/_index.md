---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet 类"
linktitle: "OtlBiDiGlyphSet"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet 类。旨在用作在 C++ 中具有单一文本方向的字形序列的参考。"
type: docs
weight: 600
url: /zh/cpp/aspose.font.otl.advancedtypographictables/otlbidiglyphset/
---
## OtlBiDiGlyphSet class


旨在作为具有单一文本方向的字形序列的参考使用。

```cpp
class OtlBiDiGlyphSet : public Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [get_Direction](./get_direction/)() |  |
| [get_FeaturesFilter](./get_featuresfilter/)() const |  |
| [get_GlyphCount](./get_glyphcount/)() override | 所有字形的计数。 |
| [get_Glyphs](./get_glyphs/)() override | 获取所有字形的集合。 |
| [get_Level](./get_level/)() |  |
| [get_OriginalSlice](./get_originalslice/)() const |  |
| [get_OriginalTextUnit](./get_originaltextunit/)() const |  |
| [get_OtlContext](./get_otlcontext/)() const |  |
| [get_ReorderedText](./get_reorderedtext/)() const |  |
| [get_ReorderedTextUnit](./get_reorderedtextunit/)() const |  |
| [get_Script](./get_script/)() const |  |
| [get_ScriptType](./get_scripttype/)() const |  |
| [get_SupportedByOTL](./get_supportedbyotl/)() |  |
| [GetGlyph](./getglyph/)(int32_t) | 获取位于 Index 位置的字形上下文。 |
| [idx_get](./idx_get/)(int32_t) override | 获取指定索引处的 [OtlContextGlyphData](../otlcontextglyphdata/)。 |
| [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | 设置指定索引处的 [OtlContextGlyphData](../otlcontextglyphdata/)。 |
| [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) override | 在指定索引处插入一组 [OtlContextGlyphData](../otlcontextglyphdata/) 类型的元素。 |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [RemoveAt](./removeat/)(int32_t) override | 移除指定索引处的字形。 |
| [SetOriginalSlice](./setoriginalslice/)(const System::SharedPtr\<GlyphSetSlice\>\&) |  |
| [SetOriginalTextUnit](./setoriginaltextunit/)(const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SetOtlContext](./setotlcontext/)(const System::SharedPtr\<OtlTextContext\>\&) |  |
| [SetReordedredText](./setreordedredtext/)(const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SwapGlyphs](./swapglyphs/)(int32_t, int32_t) | 交换字形上下文。 |
| [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | 更新指定索引处的字形上下文数据。 |
## 另请参阅

* Class [IOtlGlyphSequence](../iotlglyphsequence/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
