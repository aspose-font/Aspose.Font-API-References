---
title: "Clase Type1Font"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Type1.Type1Font. Representa una fuente Type1."
type: docs
weight: 1500
url: /es/net/aspose.font.type1/type1font/
---
## Type1Font class

Representa la fuente Type1.

```csharp
public class Type1Font : Font
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Obtiene la codificación de la fuente. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Obtiene la definición de la fuente. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Obtiene la familia de fuentes. El establecedor de la familia de fuentes aún no está implementado. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Obtiene el nombre de la cara de la fuente. El setter del nombre de la cara de la fuente aún no está implementado. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Obtiene los nombres de la fuente. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtiene la funcionalidad de guardado de la fuente. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Obtiene el estilo de la fuente. Este es un valor calculado y representado en tipo generalizado. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Obtiene el tipo de fuente. Devuelve el valor FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesor de glifos de fuente. Recupera glifos e identificadores de glifos. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Especificación del tipo de identificador de glifo. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Obtiene las métricas de la fuente. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Obtiene el número de glifos en la fuente. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Obtiene los nombres de fuentes postscript. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Obtiene el estilo de la fuente. Este es un valor de cadena cruda proporcionado por el archivo de fuente. El setter de Style aún no está implementado. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Convierte la Font a otro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convierte la font a otro formato usando las opciones de conversión especificadas. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Devuelve una matriz de todos los IDs de glifos disponibles en la fuente. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. El ID de glifo de una fuente Type1 puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Devuelve el glifo por ID de glifo. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. El ID de glifo de una fuente Type1 puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Devuelve el glifo por id de glifo. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Devuelve el glifo por id de glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtiene la representación de glifos para el texto. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Guarda la Font en el formato original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Guarda la Font en el formato original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Guarda la Font en el formato especificado. |

### Ver también

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


