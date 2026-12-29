---
title: "Clase TtfFontMetrics"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Ttf.TtfFontMetrics. Representa las métricas de fuentes TTF"
type: docs
weight: 920
url: /es/net/aspose.font.ttf/ttffontmetrics/
---
## TtfFontMetrics class

Representa las métricas de la fuente TTF.

```csharp
public class TtfFontMetrics : FontMetrics
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Ascender](../../aspose.font.ttf/ttffontmetrics/ascender/) { get; set; } | Obtiene el valor de ascender. |
| override [Descender](../../aspose.font.ttf/ttffontmetrics/descender/) { get; set; } | Obtiene el valor de descender. |
| override [FontBBox](../../aspose.font.ttf/ttffontmetrics/fontbbox/) { get; } | Obtiene el valor de FontBBox. |
| override [FontMatrix](../../aspose.font.ttf/ttffontmetrics/fontmatrix/) { get; } | Obtiene el valor de FontBBox. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtiene el valor de IsFixedPitch. |
| override [LineGap](../../aspose.font.ttf/ttffontmetrics/linegap/) { get; } | Obtiene el valor de LineGap. |
| override [TypoAscender](../../aspose.font.ttf/ttffontmetrics/typoascender/) { get; set; } | Obtiene el valor de TypoAscender. |
| override [TypoDescender](../../aspose.font.ttf/ttffontmetrics/typodescender/) { get; set; } | Obtiene el valor de TypoDescender. |
| override [TypoLineGap](../../aspose.font.ttf/ttffontmetrics/typolinegap/) { get; } | Obtiene el valor de TypoLineGap. |
| override [UnitsPerEM](../../aspose.font.ttf/ttffontmetrics/unitsperem/) { get; set; } | Obtiene el valor de UnitsPerEM. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Devuelve el ascender para un tamaño de fuente específico. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Devuelve el BBox del glifo. Devuelve FontBBox si el BBox no estaba definido para el glifo. Puede ser sobrescrito por herederos de codificación de fuentes específicas. |
| override [GetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/getglyphwidth/)(GlyphId) | Devuelve el ancho del glifo por su id. |
| override [GetKerningValue](../../aspose.font.ttf/ttffontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Devuelve el valor de kerning para el par de glifos. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Devuelve el espacio entre líneas para un tamaño de fuente específico. |
| override [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring)(string, double) | Mide la cadena y devuelve el ancho de la cadena. |
| [MeasureString](../../aspose.font.ttf/ttffontmetrics/measurestring/#measurestring_1)(uint[], double) | Mide el texto representado como una matriz de códigos de caracteres y devuelve el ancho de la cadena. |
| override [SetGlyphWidth](../../aspose.font.ttf/ttffontmetrics/setglyphwidth/)(GlyphId, double) | Establece el ancho del glifo. |

### Ver también

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


