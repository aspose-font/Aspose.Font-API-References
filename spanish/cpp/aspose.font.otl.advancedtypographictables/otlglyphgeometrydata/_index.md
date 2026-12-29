---
title: "Clase Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData"
linktitle: "OtlGlyphGeometryData"
second_title: "Aspose.Font para C++"
description: "Clase Aspose::Font::Otl::AdvancedTypographicTables::OtlGlyphGeometryData. Representa los datos de geometría del glifo en C++."
type: docs
weight: 900
url: /es/cpp/aspose.font.otl.advancedtypographictables/otlglyphgeometrydata/
---
## OtlGlyphGeometryData class


Representa los datos de geometría del glifo.

```cpp
class OtlGlyphGeometryData : public System::Object
```

## Métodos

| Método | Descripción |
| --- | --- |
| [get_Width](./get_width/)() const | ancho de la geometría del glifo |
| [get_XAdvance](./get_xadvance/)() const | avance del glifo en x |
| [get_XOffset](./get_xoffset/)() const | desplazamiento x del glifo |
| [get_XPlacement](./get_xplacement/)() const | posición x del glifo |
| [get_YAdvance](./get_yadvance/)() const | avance del glifo en y |
| [get_YOffset](./get_yoffset/)() const | desplazamiento y del glifo |
| [get_YPlacement](./get_yplacement/)() const | posición y del glifo |
| [OtlGlyphGeometryData](./otlglyphgeometrydata/)() |  |
| [set_Width](./set_width/)(int32_t) | ancho de la geometría del glifo |
| [set_XAdvance](./set_xadvance/)(int32_t) | avance del glifo en x |
| [set_XOffset](./set_xoffset/)(int32_t) | desplazamiento x del glifo |
| [set_XPlacement](./set_xplacement/)(int32_t) | posición x del glifo |
| [set_YAdvance](./set_yadvance/)(int32_t) | avance del glifo en y |
| [set_YOffset](./set_yoffset/)(int32_t) | desplazamiento y del glifo |
| [set_YPlacement](./set_yplacement/)(int32_t) | posición y del glifo |
## Campos

| Campo | Descripción |
| --- | --- |
| [OffsetsResolved](./offsetsresolved/) | Bandera de servicio. Necesaria para excluir múltiples cálculos de los campos XOffset/YXOffset al ejecutar lógica especial para calcular estos desplazamientos. |
| [OriginX](./originx/) | Campo de servicio. No está presente en los datos de fuente OTL, pero este valor (posición x) se utiliza para calcular XOffset mediante lógica especial después de que se apliquen todas las búsquedas de posicionamiento. Necesario para el cálculo de la coordenada del glifo de marca relacionado. |
| [OriginY](./originy/) | Campo de servicio. No está presente en los datos de fuente OTL, pero este valor (posición y) se utiliza para calcular YOffset mediante lógica especial después de que se apliquen todas las búsquedas de posicionamiento. Necesario para el cálculo de la coordenada del glifo de marca relacionado. |
## Ver también

* Class [Object](../../system/object/)
* Namespace [Aspose::Font::Otl::AdvancedTypographicTables](../)
* Library [Aspose.Font for C++](../../)
