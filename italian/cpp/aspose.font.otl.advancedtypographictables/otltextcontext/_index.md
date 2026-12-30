---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext classe"
linktitle: "OtlTextContext"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlTextContext classe. Rappresenta il contesto per il testo nel senso dell'elaborazione OpenType Layout in C++."
type: docs
weight: 1200
url: /it/cpp/aspose.font.otl.advancedtypographictables/otltextcontext/
---
## OtlTextContext class


Rappresenta il contesto del testo nel senso dell'elaborazione OpenType Layout.

```cpp
class OtlTextContext : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [AttachGlyphSets](./attachglyphsets/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlBiDiGlyphSet\>\>\>\&) |  |
| [get_BidiAnalysisResult](./get_bidianalysisresult/)() const | Progettato per contenere i risultati dell'analisi Bidi del testo di input. |
| [get_CurrentFeature](./get_currentfeature/)() const | Riferimento alla funzionalità applicata al font al momento attuale. |
| [get_CurrentGlyphSet](./get_currentglyphset/)() |  |
| [get_CurrentGlyphSetIndex](./get_currentglyphsetindex/)() const |  |
| [get_Font](./get_font/)() const | Restituisce il font che è proprietario del contesto OpenType Layout corrente. |
| [get_Glyphs](./get_glyphs/)() |  |
| [get_IsGPOSApplied](./get_isgposapplied/)() const | Questa variabile deve essere impostata nel caso in cui siano stati applicati lookup GPOS simultaneamente a qualsiasi glifo. |
| [get_IsMarksWithZero](./get_ismarkswithzero/)() const | Imposta il criterio per il calcolo della larghezza del glifo del segno. Se vero, la larghezza del segno è considerata 0, altrimenti deve essere usata la larghezza avanzata del glifo. Considerare la larghezza del segno come 0 per i lookup di posizionamento può avere senso per le lingue araba e siriaca. |
| [get_IsOtlFont](./get_isotlfont/)() const | Rileva se il supporto [Otl](../../aspose.font.otl/) può essere fornito per il testo del contesto. |
| [get_LookupsSharedData](./get_lookupsshareddata/)() const |  |
| [get_Text](./get_text/)() const | Restituisce il testo di input. |
| [get_XFontSize](./get_xfontsize/)() const | [Font](../../aspose.font/font/) x ppem. |
| [get_YFontSize](./get_yfontsize/)() const | [Font](../../aspose.font/font/) y ppem. |
| [OtlTextContext](./otltextcontext/)(const System::String\&, const System::SharedPtr\<Ttf::TtfFont\>\&, const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&, bool) |  |
| [set_CurrentFeature](./set_currentfeature/)(const System::SharedPtr\<TtfFeatureTable\>\&) | Riferimento alla funzionalità applicata al font al momento attuale. |
| [set_IsGPOSApplied](./set_isgposapplied/)(bool) | Questa variabile deve essere impostata nel caso in cui siano stati applicati lookup GPOS simultaneamente a qualsiasi glifo. |
| [set_XFontSize](./set_xfontsize/)(uint16_t) | [Font](../../aspose.font/font/) x ppem. |
| [set_YFontSize](./set_yfontsize/)(uint16_t) | [Font](../../aspose.font/font/) y ppem. |
| [SetBidiAnalysisResult](./setbidianalysisresult/)(const System::SharedPtr\<Aspose::Font::Ttf::AdvancedTypographicTables::ArabicSupport::BidiAnalysisResult\>\&) |  |
| [SetCurrentGlyphSetIndex](./setcurrentglyphsetindex/)(int32_t) |  |
| [SetMarksWithZero](./setmarkswithzero/)(bool) | Imposta la variabile IsMarksWithZero. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
