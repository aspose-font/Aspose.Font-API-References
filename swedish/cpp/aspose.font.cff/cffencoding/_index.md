---
title: "Aspose::Font::Cff::CffEncoding klass"
linktitle: "CffEncoding"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Cff::CffEncoding klass. Representerar CFF‑teckensnittskodning i C++."
type: docs
weight: 100
url: /sv/cpp/aspose.font.cff/cffencoding/
---
## CffEncoding class


Representerar CFF [Font](../../aspose.font/font/) kodning.

```cpp
class CffEncoding : public Aspose::Font::IFontEncoding,
                    public Aspose::Font::ISupportsNameAddressing
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [DecodeToGid](./decodetogid/)(uint32_t) override | Hämtar Gid för angivet charCode. Denna metod är avsedd för CFF CIDFonts, där charCode måste vara ett giltigt CID‑värde. Glyf‑id är ett unikt nummer för en glyf, som är beroende av teckensnittstyp. CFF [Font](../../aspose.font/font/) glyf‑id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). |
| [DecodeToGidParameterized](./decodetogidparameterized/)(const System::SharedPtr\<IEncodingParameters\>\&, uint32_t) override | Parametriserad avkodningsmetod. Stöds inte för CFF [Font](../../aspose.font/font/)‑typ. |
| [Encode](./encode/)(uint32_t, uint32_t) override | Kodar glyphen. Stöds inte för CFF [Font](../../aspose.font/font/) typer. |
| [GetNameToCharCodeIndex](./getnametocharcodeindex/)() override | Returnerar namn till teckenkodningskarta. Obs: teckenkod är inte en unicode. Teckenkod är ett teckenindex i [Font](../../aspose.font/font/) kodning "tabell". |
| [GetNameToGidIndex](./getnametogidindex/)() | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i [Font](../../aspose.font/font/) kodning "tabell". |
| [GetNameToSidIndex](./getnametosidindex/)() | Returnerar namn till teckenkodningskarta. Obs: Teckenkod är inte en unicode. Teckenkod är ett teckenindex i [Font](../../aspose.font/font/) kodning "tabell". |
| [GetSidName](./getsidname/)(int32_t) | Hämtar namn för den angivna SID. |
| [GidToUnicode](./gidtounicode/)(const System::SharedPtr\<Glyphs::GlyphId\>\&) override | Avkodar Gid till unicode. Glyph-id är ett unikt nummer för en glyph, som beror på typsnittstyp. CFF [Font](../../aspose.font/font/) glyph-id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). |
| [UnicodeToGid](./unicodetogid/)(uint32_t) override | Avkodar en unicode och returnerar glyph-id. Glyph-id är ett unikt nummer för en glyph, som beror på typsnittstyp. CFF [Font](../../aspose.font/font/) glyph-id kan vara en instans av klassen ([GlyphStringId](../)) eller klassen ([GlyphUInt32Id](../)). |
## Se även

* Class [IFontEncoding](../../aspose.font/ifontencoding/)
* Class [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* Namespace [Aspose::Font::Cff](../)
* Library [Aspose.Font for C++](../../)
