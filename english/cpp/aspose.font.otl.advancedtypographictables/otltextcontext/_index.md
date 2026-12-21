---
title: Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext class
linktitle: OtlTextContext
second_title: Aspose.Font for C++
description: 'Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext class. Represents context for text in sense of OpenType Layout processing in C++.'
type: docs
weight: 1200
url: /cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Represents context for text in sense of OpenType Layout processing.

```cpp
class OtlTextContext : public System::Object
```

## Methods

| Method | Description |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Designed to hold results of input text Bidi analysis. |
| [get_CurrentFeature](./get_currentfeature/)() const | Reference on feature applying to the font at current time. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Returns font which is owner for current OpenType Layout context. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | This variable must be setted in case if any GPOS lookups was applied at once to any glyph. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Sets matter for mark's glyph width calculation If true mark's width considered as 0, else glyph advanced width must be used. Consideration mark's width as 0 for positioning lookups could have sense for arabic and syriac languages. |
| [get_IsOtlFont](./get_isotlfont/)() const | Detects whether [Otl](../../aspose.font.otl/) support can be provided for context's text. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Returns input text. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Reference on feature applying to the font at current time. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | This variable must be setted in case if any GPOS lookups was applied at once to any glyph. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Sets IsMarksWithZero variable. |
## See Also

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
