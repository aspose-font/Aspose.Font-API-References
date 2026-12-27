---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext clase"
linktitle: "OtlTextContext"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext. Representa el contexto para texto en el sentido del procesamiento de OpenType Layout en C++."
type: docs
weight: 1200
url: /es/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Representa el contexto del texto en el sentido del procesamiento de OpenType Layout.

```cpp
class OtlTextContext : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Diseñado para contener los resultados del análisis Bidi del texto de entrada. |
| [get_CurrentFeature](./get_currentfeature/)() const | Referencia sobre la característica aplicada a la fuente en el momento actual. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Devuelve la fuente que es propietaria del contexto OpenType Layout actual. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Esta variable debe establecerse en caso de que se haya aplicado alguna búsqueda GPOS simultáneamente a cualquier glifo. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Establece el criterio para el cálculo del ancho del glifo de la marca. Si es verdadero, el ancho de la marca se considera 0; de lo contrario, se debe usar el ancho avanzado del glifo. Considerar el ancho de la marca como 0 para búsquedas de posicionamiento puede tener sentido para los idiomas árabe y siríaco. |
| [get_IsOtlFont](./get_isotlfont/)() const | Detecta si se puede proporcionar soporte de [Otl](../../aspose.font.otl/) para el texto del contexto. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Devuelve el texto de entrada. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Referencia sobre la característica aplicada a la fuente en el momento actual. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Esta variable debe establecerse en caso de que se haya aplicado alguna búsqueda GPOS simultáneamente a cualquier glifo. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Establece la variable IsMarksWithZero. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
