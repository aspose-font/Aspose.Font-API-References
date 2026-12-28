---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData-klass"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font för C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData-klass. Representerar glyfens geometridata i C++."
type: docs
weight: 900
url: /sv/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Representerar glyfens geometridata.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Metoder

| Metod | Beskrivning |
| --- | --- |
| [get_Width](./get_width/)() const | glyfens geometribredd |
| [get_XAdvance](./get_xadvance/)() const | glyphens förskjutning för x |
| [get_XOffset](./get_xoffset/)() const | glyphens x offset |
| [get_XPlacement](./get_xplacement/)() const | glyphens x position |
| [get_YAdvance](./get_yadvance/)() const | glyphens förskjutning för y |
| [get_YOffset](./get_yoffset/)() const | glyphens y offset |
| [get_YPlacement](./get_yplacement/)() const | glyphens y position |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | glyfens geometribredd |
| [set_XAdvance](./set_xadvance/)(int32_t) | glyphens förskjutning för x |
| [set_XOffset](./set_xoffset/)(int32_t) | glyphens x offset |
| [set_XPlacement](./set_xplacement/)(int32_t) | glyphens x position |
| [set_YAdvance](./set_yadvance/)(int32_t) | glyphens förskjutning för y |
| [set_YOffset](./set_yoffset/)(int32_t) | glyphens y offset |
| [set_YPlacement](./set_yplacement/)(int32_t) | glyphens y position |
## Fält

| Fält | Beskrivning |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Serviceflagga. Behövs för att utesluta flera beräkningar av XOffset/YXOffset-fält när speciell logik körs för att beräkna dessa offset. |
| [OriginX](./originx/) | Servicefält. Det finns inte i OTL-teckensnittsdata, men detta värde (x position) används för att beräkna XOffset med speciell logik efter att alla placeringsuppslag har tillämpats. Behövs för beräkning av koordinat för relaterad mark‑glyph. |
| [OriginY](./originy/) | Servicefält. Det finns inte i OTL-teckensnittsdata, men detta värde (y position) används för att beräkna YOffset med speciell logik efter att alla placeringsuppslag har tillämpats. Behövs för beräkning av koordinat för relaterad mark‑glyph. |
## Se även

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
