---
title: "Clase CffFontMetrics"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Cff.CffFontMetrics. Representa métricas de fuentes CFF"
type: docs
weight: 40
url: /es/net/aspose.font.cff/cfffontmetrics/
---
## CffFontMetrics class

Representa las métricas de la fuente CFF.

```csharp
public class CffFontMetrics : FontMetrics
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Ascender](../../aspose.font.cff/cfffontmetrics/ascender/) { get; } | Obtiene el valor Ascender. |
| override [Descender](../../aspose.font.cff/cfffontmetrics/descender/) { get; } | Obtiene el valor Descender. |
| override [FontBBox](../../aspose.font.cff/cfffontmetrics/fontbbox/) { get; } | Obtiene el valor de FontBBox. |
| override [FontMatrix](../../aspose.font.cff/cfffontmetrics/fontmatrix/) { get; } | Obtiene el valor FontMatrix. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtiene el valor de IsFixedPitch. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtiene el valor de LineGap. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtiene el valor de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtiene el valor de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtiene el valor de TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.cff/cfffontmetrics/unitsperem/) { get; } | Obtiene el valor de UnitsPerEM. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Devuelve el ascender para un tamaño de fuente específico. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| [GetFontMatrixForGlyph](../../aspose.font.cff/cfffontmetrics/getfontmatrixforglyph/)(GlyphId) | Calcula la matriz de transformación para el glifo especificado por id. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Devuelve el BBox del glifo. Devuelve FontBBox si el BBox no estaba definido para el glifo. Puede ser sobrescrito por herederos de codificación de fuentes específicas. |
| override [GetGlyphWidth](../../aspose.font.cff/cfffontmetrics/getglyphwidth/)(GlyphId) | Devuelve el ancho del glifo. Puede ser sobrescrito por herederos de codificación de fuente específicos. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Devuelve el valor de kerning para el par de glifos. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Devuelve el espacio entre líneas para un tamaño de fuente específico. |
| override [MeasureString](../../aspose.font.cff/cfffontmetrics/measurestring/)(string, double) | Mide la cadena y devuelve el ancho de la cadena. |
| override [SetGlyphWidth](../../aspose.font.cff/cfffontmetrics/setglyphwidth/)(GlyphId, double) | Establece el ancho del glifo. |

### Ver también

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


