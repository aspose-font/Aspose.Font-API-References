---
title: "Clase Font"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Font. Representa la clase base Font"
type: docs
weight: 310
url: /es/net/aspose.font/font/
---
## Font class

Representa la clase base Font.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Obtiene la codificación de la fuente. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Obtiene la definición de la fuente. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Obtiene o establece la familia de la fuente. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Obtiene o establece el nombre de la cara de la fuente. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Obtiene los nombres de la fuente. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtiene la funcionalidad de guardado de la fuente. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Obtiene el estilo de la fuente. Este es un valor calculado y representado en tipo generalizado. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Obtiene el tipo de Font. Type1, TrueType, etc. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesor de glifos de fuente. Recupera glifos e identificadores de glifos. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Especificación del tipo de id de glifo. Para los consumidores que necesitan conocer el tipo real de 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Obtiene las métricas de la fuente. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Obtiene el número de glifos en la fuente. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Obtiene los nombres de fuentes postscript. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Obtiene o establece el estilo de la fuente. Este es un valor de cadena sin procesar proporcionado por el archivo de fuente. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Abre una fuente, usando el objeto FontDefinition. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Abre una fuente, usando el tipo de fuente y la matriz de bytes de datos de la fuente. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Abre una fuente, usando el tipo de fuente y la fuente de flujo. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Abre una fuente, usando el tipo de fuente y el nombre del archivo de fuente. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Convierte la Font a otro formato. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Convierte la font a otro formato usando las opciones de conversión especificadas. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Devuelve todos los ids de glifos, disponibles en la Font. El id de glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Devuelve el glifo por id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. GlyphId - objeto derivado. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtiene la representación de glifos para el texto. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Guarda la Font en el formato original. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Guarda la Font en el formato original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Guarda la Font en el formato especificado. |

### Ver también

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


