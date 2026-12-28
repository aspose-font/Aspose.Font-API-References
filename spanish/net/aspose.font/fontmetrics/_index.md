---
title: "Clase FontMetrics"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.FontMetrics. Representa métricas de Font"
type: docs
weight: 360
url: /es/net/aspose.font/fontmetrics/
---
## FontMetrics class

Representa las métricas de la fuente Font.

```csharp
public abstract class FontMetrics : IFontMetrics
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [Ascender](../../aspose.font/fontmetrics/ascender/) { get; set; } | Obtiene el valor Ascender. |
| virtual [Descender](../../aspose.font/fontmetrics/descender/) { get; set; } | Obtiene el valor Descender. |
| virtual [FontBBox](../../aspose.font/fontmetrics/fontbbox/) { get; } | Obtiene el valor de FontBBox. |
| virtual [FontMatrix](../../aspose.font/fontmetrics/fontmatrix/) { get; } | Obtiene el valor FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtiene el valor de IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtiene el valor de LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtiene el valor de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtiene el valor de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtiene el valor de TypoLineGap. |
| virtual [UnitsPerEM](../../aspose.font/fontmetrics/unitsperem/) { get; set; } | Obtiene el valor de UnitsPerEM. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Devuelve el ascender para un tamaño de fuente específico. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Devuelve el BBox del glifo. Devuelve FontBBox si el BBox no estaba definido para el glifo. Puede ser sobrescrito por herederos de codificación de fuentes específicas. |
| virtual [GetGlyphWidth](../../aspose.font/fontmetrics/getglyphwidth/)(GlyphId) | Devuelve el ancho del glifo. Puede ser sobrescrito por herederos de codificación de fuente específicos. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Devuelve el valor de kerning para el par de glifos. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Devuelve el espacio entre líneas para un tamaño de fuente específico. |
| abstract [MeasureString](../../aspose.font/fontmetrics/measurestring/)(string, double) | Mide la cadena y devuelve el ancho de la cadena. |
| abstract [SetGlyphWidth](../../aspose.font/fontmetrics/setglyphwidth/)(GlyphId, double) | Establece el ancho del glifo. |

### Ver también

* interface [IFontMetrics](../ifontmetrics/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


