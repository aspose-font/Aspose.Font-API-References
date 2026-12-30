---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext class"
linktitle: "OtlTextContext"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext-klass. Representerar kontext för text i meningen OpenType Layout‑bearbetning i C++."
type: docs
weight: 1200
url: /sv/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Representerar kontext för text i meningen OpenType Layout‑behandling.

```cpp
class OtlTextContext : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Utformad för att hålla resultat av inmatad texts Bidi‑analys. |
| [get_CurrentFeature](./get_currentfeature/)() const | Referens till funktion som tillämpas på teckensnittet för närvarande. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Returnerar teckensnittet som äger den aktuella OpenType Layout‑kontexten. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Denna variabel måste sättas om någon GPOS‑uppslagning har tillämpats på en glyf på en gång. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Ställer in hur markeringens glyfbredd beräknas. Om true betraktas markeringens bredd som 0, annars måste glyfens avancerade bredd användas. Att betrakta markeringens bredd som 0 för positionsuppslagningar kan ha mening för arabiska och syriska språk. |
| [get_IsOtlFont](./get_isotlfont/)() const | Detekterar om [Otl](../../aspose.font.otl/)‑stöd kan tillhandahållas för kontextens text. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Returnerar inmatad text. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Referens till funktion som tillämpas på teckensnittet för närvarande. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Denna variabel måste sättas om någon GPOS‑uppslagning har tillämpats på en glyf på en gång. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Sätter variabeln IsMarksWithZero. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
