---
title: "Clase CffFont"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Cff.CffFont. Representa Compact Font Format CFF"
type: docs
weight: 30
url: /es/net/aspose.font.cff/cfffont/
---
## CffFont class

Representa el Formato de Fuente Compacta (CFF).

```csharp
public class CffFont : Font
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Obtiene/establece configuraciones comunes a las fuentes CFF. Estas configuraciones se usan en diferentes escenarios y pueden modificarse para cada fuente individual. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Obtiene la codificación de la fuente. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Obtiene la definición de la fuente. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Obtiene la familia de fuentes. El establecedor de la familia de fuentes aún no está implementado. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Obtiene o establece el nombre del tipo de fuente. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Obtener nombres de fuentes. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtiene la funcionalidad de guardado de la fuente. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Obtiene el estilo de la fuente. Este es un valor calculado y representado en tipo generalizado. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Obtiene el tipo de fuente. Devuelve el valor FontType.CFF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesor de glifos de fuente. Recupera glifos e identificadores de glifos. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Obtiene la especificación del tipo de ID de glifo. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Obtiene el valor que indica que la fuente es cid-keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Obtiene las métricas de la fuente. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Obtiene el número de glifos en la fuente. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Obtiene los nombres de fuentes postscript. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Obtiene o establece el estilo de fuente. Este es un valor de cadena sin procesar proporcionado por el archivo de fuente. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Obtiene el accesor para el primer DICT de nivel superior en la estructura Top DICT INDEX. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Convierte la Font a otro formato. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convierte la font a otro formato usando las opciones de conversión especificadas. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Devuelve una matriz de todos los ids de glifos, disponibles en la Fuente. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de la Fuente CFF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Devuelve el glifo por id de glifo. El id de glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de la Fuente CFF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Devuelve el glifo por nombre de glifo. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Devuelve el glifo por id de glifo. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtiene la representación de glifos para el texto. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Obtiene el proveedor para el tipo de estructura CFF INDEX especificado. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Guarda la Font en el formato original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Guarda la Font en el formato original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Guarda la Font en el formato especificado. |

### Ver también

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


