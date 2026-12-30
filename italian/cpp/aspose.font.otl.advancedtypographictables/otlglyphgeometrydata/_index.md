---
title: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData classe"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font per C++"
description: "Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData classe. Rappresenta i dati geometrici del glyph in C++."
type: docs
weight: 900
url: /it/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Rappresenta i dati geometrici del glifo.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [get_Width](./get_width/)() const | larghezza geometrica del glyph |
| [get_XAdvance](./get_xadvance/)() const | avanzamento del glyph per x |
| [get_XOffset](./get_xoffset/)() const | offset x del glyph |
| [get_XPlacement](./get_xplacement/)() const | posizione x del glyph |
| [get_YAdvance](./get_yadvance/)() const | avanzamento del glyph per y |
| [get_YOffset](./get_yoffset/)() const | offset y del glyph |
| [get_YPlacement](./get_yplacement/)() const | posizione y del glyph |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | larghezza geometrica del glyph |
| [set_XAdvance](./set_xadvance/)(int32_t) | avanzamento del glyph per x |
| [set_XOffset](./set_xoffset/)(int32_t) | offset x del glyph |
| [set_XPlacement](./set_xplacement/)(int32_t) | posizione x del glyph |
| [set_YAdvance](./set_yadvance/)(int32_t) | avanzamento del glyph per y |
| [set_YOffset](./set_yoffset/)(int32_t) | offset y del glyph |
| [set_YPlacement](./set_yplacement/)(int32_t) | posizione y del glyph |
## Campi

| Campo | Descrizione |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Flag di servizio. Necessario per escludere calcoli multipli dei campi XOffset/YXOffset durante l'esecuzione di logica speciale per calcolare questi offset. |
| [OriginX](./originx/) | Campo di servizio. Non è presente nei dati del font OTL, ma questo valore (posizione x) è utilizzato per calcolare XOffset mediante logica speciale dopo l'applicazione di tutti i lookup di posizionamento. Necessario per il calcolo della coordinata del glyph di marcatura correlato. |
| [OriginY](./originy/) | Campo di servizio. Non è presente nei dati del font OTL, ma questo valore (posizione y) è utilizzato per calcolare YOffset mediante logica speciale dopo l'applicazione di tutti i lookup di posizionamento. Necessario per il calcolo della coordinata del glyph di marcatura correlato. |
## Vedi anche

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
