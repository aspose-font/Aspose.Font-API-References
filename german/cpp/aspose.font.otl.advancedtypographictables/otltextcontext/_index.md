---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext Klasse"
linktitle: "OtlTextContext"
second_title: "Aspose.Font für C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext Klasse. Stellt den Kontext für Text im Sinne der OpenType Layout-Verarbeitung in C++ dar."
type: docs
weight: 1200
url: /de/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Stellt den Kontext für Text im Sinne der OpenType‑Layout‑Verarbeitung dar.

```cpp
class OtlTextContext : public System::Object
```

## Methoden

| Methode | Beschreibung |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Entwickelt, um die Ergebnisse der Bidi-Analyse des Eingabetextes zu speichern. |
| [get_CurrentFeature](./get_currentfeature/)() const | Referenz für das auf die Schriftart zur aktuellen Zeit angewendete Feature. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Gibt die Schriftart zurück, die Eigentümer des aktuellen OpenType Layout-Kontexts ist. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Diese Variable muss gesetzt werden, falls irgendeine GPOS‑Lookup gleichzeitig auf ein Glyph angewendet wurde. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Legt fest, wie die Breite des Markierungs‑Glyphs berechnet wird. Wenn true, wird die Markierungsbreite als 0 betrachtet, andernfalls muss die erweiterte Glyph-Breite verwendet werden. Die Annahme, dass die Markierungsbreite 0 ist, kann für Positions‑Lookups in arabischen und syrischen Sprachen sinnvoll sein. |
| [get_IsOtlFont](./get_isotlfont/)() const | Ermittelt, ob [Otl](../../aspose.font.otl/) Unterstützung für den Text des Kontexts bereitgestellt werden kann. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Gibt den Eingabetext zurück. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Referenz für das auf die Schriftart zur aktuellen Zeit angewendete Feature. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Diese Variable muss gesetzt werden, falls irgendeine GPOS‑Lookup gleichzeitig auf ein Glyph angewendet wurde. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Setzt die Variable IsMarksWithZero. |
## Siehe auch

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
