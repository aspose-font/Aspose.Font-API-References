---
title: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet"
linktitle: "OtlBiDiGlyphSet"
second_title: "Aspose.Font per C++"
description: "classe Aspose::Font::Otl::AdvancedTypographicTables::OtlBiDiGlyphSet. Progettata per l'uso come riferimento su una sequenza di glifi con una singola direzione del testo in C++."
type: docs
weight: 600
url: /it/cpp/aspose.font.otl.advancedtypographictables/otlbidiglyphset/
---
## OtlBiDiGlyphSet class


Progettato per essere usato come riferimento su una sequenza di glifi con una singola direzione del testo.

```cpp
class OtlBiDiGlyphSet : public Aspose::Font::Otl::AdvancedTypographicTables::IOtlGlyphSequence
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Direction](./get_direction/)() |  |
| [get_FeaturesFilter](./get_featuresfilter/)() const |  |
| [get_GlyphCount](./get_glyphcount/)() override | Conteggio di tutti i glifi. |
| [get_Glyphs](./get_glyphs/)() override | Ottiene la collezione di tutti i glifi. |
| [get_Level](./get_level/)() |  |
| [get_OriginalSlice](./get_originalslice/)() const |  |
| [get_OriginalTextUnit](./get_originaltextunit/)() const |  |
| [get_OtlContext](./get_otlcontext/)() const |  |
| [get_ReorderedText](./get_reorderedtext/)() const |  |
| [get_ReorderedTextUnit](./get_reorderedtextunit/)() const |  |
| [get_Script](./get_script/)() const |  |
| [get_ScriptType](./get_scripttype/)() const |  |
| [get_SupportedByOTL](./get_supportedbyotl/)() |  |
| [GetGlyph](./getglyph/)(int32_t) | Ottiene il contesto per il glifo alla posizione Index. |
| [idx_get](./idx_get/)(int32_t) override | Ottiene il [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| [idx_set](./idx_set/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Imposta il [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| [InsertRange](./insertrange/)(int32_t, System::SharedPtr\<System::Collections::Generic::IEnumerable\<System::SharedPtr\<OtlContextGlyphData\>\>\>) override | Inserisce una collezione di elementi di tipo [OtlContextGlyphData](../otlcontextglyphdata/) all'indice specificato. |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [OtlBiDiGlyphSet](./otlbidiglyphset/)(const System::SharedPtr\<System::Collections::Generic::List\<System::SharedPtr\<OtlContextGlyphData\>\>\>\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&, const System::String\&, Common::UnicodeRangesEnum, const System::SharedPtr\<IOtlFeaturesFilter\>\&) |  |
| [RemoveAt](./removeat/)(int32_t) override | Rimuove il glifo all'indice specificato. |
| [SetOriginalSlice](./setoriginalslice/)(const System::SharedPtr\<GlyphSetSlice\>\&) |  |
| [SetOriginalTextUnit](./setoriginaltextunit/)(const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SetOtlContext](./setotlcontext/)(const System::SharedPtr\<OtlTextContext\>\&) |  |
| [SetReordedredText](./setreordedredtext/)(const System::String\&, const System::SharedPtr\<OtlBiDiTextUnitParams\>\&) |  |
| [SwapGlyphs](./swapglyphs/)(int32_t, int32_t) | Scambia i contesti dei glifi. |
| [UpdateGlyph](./updateglyph/)(int32_t, System::SharedPtr\<OtlContextGlyphData\>) override | Aggiorna i dati del contesto del glifo all'indice specificato. |
## Vedi anche

* Class [IOtlGlyphSequence](../iotlglyphsequence/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
