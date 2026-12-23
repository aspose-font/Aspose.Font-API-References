---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext 类"
linktitle: "OtlTextContext"
second_title: "Aspose.Font 适用于 C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext 类。表示在 C++ 中进行 OpenType 布局处理时的文本上下文。"
type: docs
weight: 1200
url: /zh/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


表示在 OpenType 布局处理意义上的文本上下文。

```cpp
class OtlTextContext : public System::Object
```

## 方法

| 方法 | 描述 |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | 旨在保存输入文本双向（Bidi）分析的结果。 |
| [get_CurrentFeature](./get_currentfeature/)() const | 关于当前对字体应用的特性的参考。 |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | 返回当前 OpenType 布局上下文的拥有者字体。 |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | 如果对任意字形一次性应用了任何 GPOS 查找，则必须设置此变量。 |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | 设置标记字形宽度计算的相关因素。如果为 true，则标记的宽度视为 0；否则必须使用字形的前进宽度。将标记宽度视为 0 用于定位查找在阿拉伯语和叙利亚语中可能有意义。 |
| [get_IsOtlFont](./get_isotlfont/)() const | 检测是否可以为上下文的文本提供 [Otl](../../aspose.font.otl/) 支持。 |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | 返回输入文本。 |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | 关于当前对字体应用的特性的参考。 |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | 如果对任意字形一次性应用了任何 GPOS 查找，则必须设置此变量。 |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | 设置 IsMarksWithZero 变量。 |
## 另请参阅

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
