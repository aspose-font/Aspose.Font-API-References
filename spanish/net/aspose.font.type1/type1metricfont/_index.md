---
title: "Clase Type1MetricFont"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Type1.Type1MetricFont. Implementación de fuente métrica Type1. Esta fuente type1 se crea solo con métricas. Las funciones de recuperación de glifos y algunas otras que requieren una fuente real no están permitidas; las funciones no permitidas lanzan la excepción Type1NotSupportedException. Otras propiedades FontName, Weight, Metrics y Encoding se obtienen del archivo de métricas."
type: docs
weight: 1520
url: /es/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Implementación de fuente métrica Type1. Esta fuente type1 se crea solo con métricas. Las funciones de recuperación de glifos y otras que requieren una fuente real no están permitidas; las funciones no permitidas lanzan la excepción Type1NotSupportedException. Otras propiedades (FontName, Weight, Metrics y Encoding) se obtienen del archivo de métricas.

```csharp
public class Type1MetricFont : Type1Font
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | La codificación se define en el archivo de métricas. StandardAdobeEncoding: la codificación se rellena automáticamente. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Obtiene la definición de la fuente. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Obtiene la familia de la fuente. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Obtiene el nombre de la fuente. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Obtiene los nombres de la fuente. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtiene la funcionalidad de guardado de la fuente. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Obtiene el estilo de la fuente. Este es un valor calculado y representado en tipo generalizado. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Obtiene el tipo de fuente. Devuelve el valor FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesor de glifos de fuente. Recupera glifos e identificadores de glifos. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Especificación del tipo de identificador de glifo. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Obtiene las métricas de la fuente. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Obtiene el número de glifos en la fuente. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Obtiene los nombres de fuentes postscript. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Obtiene el estilo de la fuente. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Convierte la Font a otro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convierte la font a otro formato usando las opciones de conversión especificadas. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Devuelve todos los IDs de glifos disponibles en la fuente. No compatible con el tipo `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Devuelve el glifo por ID de glifo. No compatible con el tipo `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Devuelve el glifo por ID de glifo. No compatible con el tipo `Type1MetricFont`. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Devuelve el glifo por id de glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtiene la representación de glifos para el texto. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Guarda la Font en el formato original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Guarda la Font en el formato original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Guarda la Font en el formato especificado. |

## Ejemplos

Nota: Si el archivo de métricas define Encoding como "FontSpecific", el usuario debe proporcionar la codificación específica de la siguiente manera:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u\"space\", u\"a1\", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u\"ZapfDingbats\", zapfDingbatsEncoding);

### Ver también

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


