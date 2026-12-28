---
title: "Interfaz IFontEncoding"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Interfaz Aspose.Font.IFontEncoding. Define una interfaz para la codificación de fuentes"
type: docs
weight: 530
url: /es/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Define una interfaz para la codificación de Font.

```csharp
public interface IFontEncoding
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Decodifica un código de carácter y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . Nota: el código de carácter no es necesariamente Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de fuentes. |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Método de decodificación parametrizada. Algunos tipos de fuentes pueden tener múltiples algoritmos/mapas de codificación. Por lo tanto, la interfaz [`IEncodingParameters`](../iencodingparameters/) se utiliza para crear parámetros de codificación de fuentes concretos. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Codifica el glifo. Para fuentes TTF, el charCode es Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Decodifica Gid a unicode. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el ID de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). El ID de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Decodifica un Unicode y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) . El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) . |

### Ver también

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


