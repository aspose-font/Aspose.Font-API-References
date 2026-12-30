---
title: "Класс Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext"
linktitle: "OtlTextContext"
second_title: "Aspose.Font для C++"
description: "Класс Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext. Представляет контекст текста в смысле обработки OpenType Layout в C++."
type: docs
weight: 1200
url: /ru/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Представляет контекст текста в смысле обработки OpenType Layout.

```cpp
class OtlTextContext : public System::Object
```

## Методы

| Метод | Описание |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Предназначен для хранения результатов анализа Bidi входного текста. |
| [get_CurrentFeature](./get_currentfeature/)() const | Ссылка на функцию, применяемую к шрифту в текущий момент. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Возвращает шрифт, являющийся владельцем текущего контекста OpenType Layout. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Эта переменная должна быть установлена в случае, если какие‑либо GPOS‑поисковые операции были применены одновременно к любой глифе. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Устанавливает параметр, влияющий на вычисление ширины глифа маркера. Если true, ширина маркера считается равной 0, иначе используется продвинутая ширина глифа. Рассмотрение ширины маркера как 0 для позиционных поисков может иметь смысл для арабского и сирийского языков. |
| [get_IsOtlFont](./get_isotlfont/)() const | Определяет, может ли быть предоставлена поддержка [Otl](../../aspose.font.otl/) для текста контекста. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Возвращает входной текст. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Ссылка на функцию, применяемую к шрифту в текущий момент. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Эта переменная должна быть установлена в случае, если какие‑либо GPOS‑поисковые операции были применены одновременно к любой глифе. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Устанавливает переменную IsMarksWithZero. |
## См. также

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
