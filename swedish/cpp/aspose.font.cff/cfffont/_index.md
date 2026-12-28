---
title: "Aspose::Font::Cff::CffFont class"
linktitle: "CffFont"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffFont class. Representerar Compact Font Format (CFF) i C++."
type: docs
weight: 200
url: /sv/cpp/aspose.font.cff/cfffont/
---
## CffFont class


Representerar Compact [Font](../../aspose.font/font/) Format (CFF).

```cpp
class CffFont : public Aspose::Font::Font
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [Convert](./convert/)(Aspose::Font::FontType) override | Konverterar [Font](../../aspose.font/font/) till ett annat format. |
| [get_CommonFontsSettings](./get_commonfontssettings/)() const | Hämtar/anger inställningar gemensamma för CFF-teckensnitt. Dessa inställningar används i olika scenarier och kan ändras för varje enskilt teckensnitt. |
| [get_Encoding](./get_encoding/)() override | Hämtar [Font](../../aspose.font/font/) kodning. |
| [get_FontDefinition](./get_fontdefinition/)() override | Hämtar [Font](../../aspose.font/font/) definition. |
| [get_FontFamily](./get_fontfamily/)() override | Hämtar [Font](../../aspose.font/font/) familj. Inställaren för [Font](../../aspose.font/font/) familj är ännu inte implementerad. |
| [get_FontName](./get_fontname/)() override | Hämtar [Font](../../aspose.font/font/) ansiktsnamn. |
| [get_FontNames](./get_fontnames/)() override | Hämta [Font](../../aspose.font/font/) namn. |
| [get_FontStyle](./get_fontstyle/)() override | Hämtar [Font](../../aspose.font/font/) stil. Detta är ett värde som beräknas och representeras i en generaliserad typ. |
| [get_FontType](./get_fonttype/)() override | Hämtar [Font](../../aspose.font/font/) typ. Returnerar [FontType.CFF](../../aspose.font/fonttype/) värde. |
| [get_GlyphIdType](./get_glyphidtype/)() override | Hämtar specifikation för glyph-id-typ. |
| [get_IsCidKeyedFont](./get_iscidkeyedfont/)() | Hämtar värde som indikerar att [Font](../../aspose.font/font/) är cid-nycklad. |
| [get_Metrics](./get_metrics/)() override | Hämtar [Font](../../aspose.font/font/) metriker. |
| [get_NumGlyphs](./get_numglyphs/)() override | Hämtar antalet glyfer i [Font](../../aspose.font/font/). |
| [get_PostscriptNames](./get_postscriptnames/)() override | Hämtar postscript [Font](../../aspose.font/font/) namn. |
| [get_Style](./get_style/)() override | Hämtar [Font](../../aspose.font/font/) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](../../aspose.font/font/) fil. |
| [get_TopDictDataProvider](./get_topdictdataprovider/)() | Hämtar åtkomstmetod för den första top-nivå DICT i Top DICT INDEX-strukturen. |
| [GetAllGlyphIds](./getallglyphids/)() override | Returnerar en array med alla glyfid:n, tillgängliga i [Font](../../aspose.font/font/). Glyf‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. CFF [Font](../../aspose.font/font/) glyf‑id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). |
| [GetGlyphById](./getglyphbyid/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Returnerar en glyf med glyf‑id. Glyf‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. CFF [Font](../../aspose.font/font/) glyf‑id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). |
| [GetGlyphById](./getglyphbyid/)(const System::String\&) | Returnerar en glyf med glyfnamn. |
| [GetGlyphById](./getglyphbyid/)(const uint32_t\&) | Returnerar glyf efter glyfid. |
| [GetIndexDataProvider](./getindexdataprovider/)(CffDataProviders::CffIndexProviderType) | Hämtar leverantör för den angivna CFF INDEX‑strukturtypen. |
| [set_CommonFontsSettings](./set_commonfontssettings/)(const System::SharedPtr\<CffFontsSettings\>\&) | Hämtar/anger inställningar gemensamma för CFF-teckensnitt. Dessa inställningar används i olika scenarier och kan ändras för varje enskilt teckensnitt. |
| [set_FontFamily](./set_fontfamily/)(System::String) override | Hämtar [Font](../../aspose.font/font/) familj. Inställaren för [Font](../../aspose.font/font/) familj är ännu inte implementerad. |
| [set_FontName](./set_fontname/)(System::String) override | Ställer in [Font](../../aspose.font/font/) ansiktsnamn. |
| [set_Style](./set_style/)(System::String) override | Ställer in [Font](../../aspose.font/font/) stil. Detta är ett rått strängvärde som tillhandahålls av [Font](../../aspose.font/font/)‑filen. |
## Se även

* Class [Font](../../aspose.font/font/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
