---
title: "Clase TtfFont"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Ttf.TtfFont. Representa la fuente TrueType TTF"
type: docs
weight: 910
url: /es/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Representa la fuente TrueType (TTF).

```csharp
public class TtfFont : Font
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Obtiene la fuente CFF si está presente. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Obtiene la codificación de la fuente. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Obtiene la definición de la fuente. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Obtiene o establece la familia de la fuente. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Obtiene o establece el nombre de la cara de la fuente. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Obtiene los nombres de la fuente. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtiene la funcionalidad de guardado de la fuente. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Obtiene el estilo de la fuente. Este es un valor calculado y representado en tipo generalizado. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Obtiene el tipo de fuente. Devuelve el valor FontType.TTF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesor de glifos de fuente. Recupera glifos e identificadores de glifos. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Obtiene la especificación del tipo de ID de glifo. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Devuelve true en caso de que la fuente sea simbólica. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Obtiene las métricas de la fuente. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Obtiene el número de glifos en la fuente. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Obtiene los nombres de la fuente Postscript. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Obtiene o establece el estilo de la fuente. Este es un valor de cadena sin procesar proporcionado por el archivo de fuente. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Obtiene las tablas TTF. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Convierte la Font a otro formato. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Convierte la font a otro formato usando las opciones de conversión especificadas. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Convierte la Font a otro formato con un conjunto de caracteres limitado |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Convierte la font a otro formato con un conjunto de caracteres limitado usando las opciones de conversión especificadas. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Devuelve una matriz de todos los ids de glifo, disponibles en la Font. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de la Font TTF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). La dirección de glifos por nombre (string) es compatible con las Fuentes TTF mediante el mapeo de la tabla Post. En caso de una Font CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Devuelve el glifo por id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de la Font TTF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). La dirección de glifos por nombre (string) es compatible con las Fuentes TTF mediante el mapeo de la tabla Post. En caso de una Font CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Devuelve el glifo por nombre de glifo. La dirección de glifos por nombre (string) es compatible con las fuentes TTF mediante el mapeo de la tabla Post. En caso de una Font CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Devuelve el glifo por id de glifo. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Obtiene un glifo por el identificador de glifo proporcionado y llena la lista de identificadores de glifo pasada con los componentes de este glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de la Font TTF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). La dirección de glifos por nombre (string) es compatible con las Fuentes TTF mediante el mapeo de la tabla Post. En caso de una Font CFF, se utilizan las estructuras CFF para direccionar los glifos por nombre. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Obtiene un glifo por el nombre de glifo proporcionado y llena la lista de identificadores de glifo pasada con los componentes de este glifo. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Obtiene un glifo por el índice de glifo proporcionado y llena la lista de identificadores de glifo pasada con los componentes de este glifo. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Obtenga la representación de los glifos para el texto. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Guarda la Font en el formato original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Guarda la Font en el formato original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Guarda la Font en el formato especificado. |

### Ver también

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


