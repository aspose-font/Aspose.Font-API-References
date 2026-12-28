---
title: "Interfaz IGlyphAccessor"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Interfaz Aspose.Font.Glyphs.IGlyphAccessor. Define la funcionalidad para recuperar los identificadores de glifos especificados y los glifos"
type: docs
weight: 500
url: /es/net/aspose.font.glyphs/iglyphaccessor/
---
## IGlyphAccessor interface

Define la funcionalidad para recuperar los identificadores de glifo especificados y los glifos.

```csharp
public interface IGlyphAccessor
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [GlyphIdType](../../aspose.font.glyphs/iglyphaccessor/glyphidtype/) { get; } | Especificación del tipo de identificador de glifo. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetAllGlyphIds](../../aspose.font.glyphs/iglyphaccessor/getallglyphids/)() | Devuelve todos los identificadores de glifos disponibles en la Fuente. El identificador de glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.glyphs/iglyphaccessor/getglyphbyid/)(GlyphId) | Devuelve el glifo por su identificador de glifo. El identificador de glifo es un número único para un glifo, que depende del tipo de fuente. GlyphId es un objeto derivado. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../glyphuint32id/)). |
| [GetGlyphsForText](../../aspose.font.glyphs/iglyphaccessor/getglyphsfortext/)(string) | Obtenga la representación de los glifos para el texto. |

### Ver también

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


