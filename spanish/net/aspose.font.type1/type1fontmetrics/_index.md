---
title: "Clase Type1FontMetrics"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Type1.Type1FontMetrics. Representa métricas de fuentes Type1."
type: docs
weight: 1510
url: /es/net/aspose.font.type1/type1fontmetrics/
---
## Type1FontMetrics class

Representa las métricas de la fuente Type1.

```csharp
public class Type1FontMetrics : FontMetrics
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Ascender](../../aspose.font.type1/type1fontmetrics/ascender/) { get; } | Obtiene el valor de ascender. |
| [CapHeight](../../aspose.font.type1/type1fontmetrics/capheight/) { get; } | Obtiene el valor de la altura de mayúsculas. |
| override [Descender](../../aspose.font.type1/type1fontmetrics/descender/) { get; } | Obtiene el valor de descender. |
| override [FontBBox](../../aspose.font.type1/type1fontmetrics/fontbbox/) { get; } | Obtiene el valor de FontBBox. |
| override [FontMatrix](../../aspose.font.type1/type1fontmetrics/fontmatrix/) { get; } | Obtiene la matriz de transformación de la fuente. |
| [IsFixedPitch](../../aspose.font/fontmetrics/isfixedpitch/) { get; } | Obtiene el valor de IsFixedPitch. |
| [ItalicAngle](../../aspose.font.type1/type1fontmetrics/italicangle/) { get; } | Obtiene el valor del ángulo de cursiva. |
| virtual [LineGap](../../aspose.font/fontmetrics/linegap/) { get; } | Obtiene el valor de LineGap. |
| [StdHW](../../aspose.font.type1/type1fontmetrics/stdhw/) { get; } | Obtiene el valor de StdHW. |
| [StdVW](../../aspose.font.type1/type1fontmetrics/stdvw/) { get; } | Obtiene el valor de StdVW. |
| virtual [TypoAscender](../../aspose.font/fontmetrics/typoascender/) { get; set; } | Obtiene el valor de TypoAscender. |
| virtual [TypoDescender](../../aspose.font/fontmetrics/typodescender/) { get; set; } | Obtiene el valor de TypoDescender. |
| virtual [TypoLineGap](../../aspose.font/fontmetrics/typolinegap/) { get; } | Obtiene el valor de TypoLineGap. |
| [UnderlinePosition](../../aspose.font.type1/type1fontmetrics/underlineposition/) { get; } | Obtiene el valor de la posición del subrayado. |
| [UnderlineThickness](../../aspose.font.type1/type1fontmetrics/underlinethickness/) { get; } | Obtiene el valor del grosor del subrayado. |
| override [UnitsPerEM](../../aspose.font.type1/type1fontmetrics/unitsperem/) { get; set; } | Obtiene el valor de UnitsPerEM del subrayado. |
| [Weight](../../aspose.font.type1/type1fontmetrics/weight/) { get; } | Obtiene el peso. |
| [XHeight](../../aspose.font.type1/type1fontmetrics/xheight/) { get; } | Obtiene el valor de XHeight. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| virtual [GetAscender](../../aspose.font/fontmetrics/getascender/)(double) | Devuelve el ascender para un tamaño de fuente específico. |
| virtual [GetDescender](../../aspose.font/fontmetrics/getdescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetGlyphBBox](../../aspose.font/fontmetrics/getglyphbbox/)(GlyphId) | Devuelve el BBox del glifo. Devuelve FontBBox si el BBox no estaba definido para el glifo. Puede ser sobrescrito por herederos de codificación de fuentes específicas. |
| override [GetGlyphWidth](../../aspose.font.type1/type1fontmetrics/getglyphwidth/)(GlyphId) | Devuelve el ancho del glifo. Puede ser sobrescrito por herederos de codificación de fuente específicos. |
| virtual [GetKerningValue](../../aspose.font/fontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Devuelve el valor de kerning para el par de glifos. |
| virtual [GetTypoAscender](../../aspose.font/fontmetrics/gettypoascender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoDescender](../../aspose.font/fontmetrics/gettypodescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| virtual [GetTypoLineGap](../../aspose.font/fontmetrics/gettypolinegap/)(double) | Devuelve el espacio entre líneas para un tamaño de fuente específico. |
| override [MeasureString](../../aspose.font.type1/type1fontmetrics/measurestring/)(string, double) | Mide la cadena y devuelve el ancho de la cadena. |
| override [SetGlyphWidth](../../aspose.font.type1/type1fontmetrics/setglyphwidth/)(GlyphId, double) | Establece el ancho del glifo. No soportado actualmente. |

### Ver también

* class [FontMetrics](../../aspose.font/fontmetrics/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


