---
title: "Interfaz IFontMetrics"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Interfaz Aspose.Font.IFontMetrics. Define una interfaz para herramientas de métricas de Font"
type: docs
weight: 540
url: /es/net/aspose.font/ifontmetrics/
---
## IFontMetrics interface

Define una interfaz para las herramientas de métricas de Font.

```csharp
public interface IFontMetrics
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Ascender](../../aspose.font/ifontmetrics/ascender/) { get; set; } | Obtiene el valor ascendente de la Font en unidades de fuente. |
| [Descender](../../aspose.font/ifontmetrics/descender/) { get; set; } | Obtiene el valor descendente de la Font en unidades de fuente. |
| [FontBBox](../../aspose.font/ifontmetrics/fontbbox/) { get; } | Obtiene el cuadro delimitador de la Font. |
| [FontMatrix](../../aspose.font/ifontmetrics/fontmatrix/) { get; } | Obtiene la matriz de transformación de la fuente. |
| [IsFixedPitch](../../aspose.font/ifontmetrics/isfixedpitch/) { get; } | Verdadero, si la Font es monoespaciada. |
| [LineGap](../../aspose.font/ifontmetrics/linegap/) { get; } | Obtiene el valor LineGap de la Font en unidades de Font. |
| [TypoAscender](../../aspose.font/ifontmetrics/typoascender/) { get; set; } | Obtiene el valor ascendente tipográfico de la Font en unidades de fuente. |
| [TypoDescender](../../aspose.font/ifontmetrics/typodescender/) { get; set; } | Obtiene el valor descendente tipográfico de la Font en unidades de Font. |
| [TypoLineGap](../../aspose.font/ifontmetrics/typolinegap/) { get; } | Obtiene el valor tipográfico LineGap de la Font en unidades de Font. |
| [UnitsPerEM](../../aspose.font/ifontmetrics/unitsperem/) { get; set; } | Obtiene unidades por em. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetAscender](../../aspose.font/ifontmetrics/getascender/)(double) | Devuelve el ascender para un tamaño de fuente específico. |
| [GetDescender](../../aspose.font/ifontmetrics/getdescender/)(double) | Devuelve el descender para un tamaño de fuente específico. |
| [GetGlyphBBox](../../aspose.font/ifontmetrics/getglyphbbox/)(GlyphId) | Devuelve el BBox del glifo. |
| [GetGlyphWidth](../../aspose.font/ifontmetrics/getglyphwidth/)(GlyphId) | Devuelve el ancho del glifo. |
| [GetKerningValue](../../aspose.font/ifontmetrics/getkerningvalue/)(GlyphId, GlyphId) | Devuelve el valor de kerning para el par de glifos. |
| [GetTypoAscender](../../aspose.font/ifontmetrics/gettypoascender/)(double) | Devuelve el ascendente tipográfico para un tamaño específico de Font. |
| [GetTypoDescender](../../aspose.font/ifontmetrics/gettypodescender/)(double) | Devuelve el descendente tipográfico para un tamaño específico de Font. |
| [GetTypoLineGap](../../aspose.font/ifontmetrics/gettypolinegap/)(double) | Devuelve el espacio entre líneas para un tamaño de fuente específico. |
| [MeasureString](../../aspose.font/ifontmetrics/measurestring/)(string, double) | Mide la cadena y devuelve el ancho de la cadena. |
| [SetGlyphWidth](../../aspose.font/ifontmetrics/setglyphwidth/)(GlyphId, double) | Establece el ancho del glifo. |

### Ver también

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


