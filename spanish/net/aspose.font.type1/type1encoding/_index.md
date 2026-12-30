---
title: "Clase Type1Encoding"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Type1.Type1Encoding. Representa la codificación de fuentes Type1."
type: docs
weight: 1490
url: /es/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Representa la codificación de fuentes Type1.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Decodifica Gid a unicode. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el ID de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). El ID de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Método de decodificación parametrizado. No compatible con fuentes Type1. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Codifica el glifo. Para fuentes TTF el código de carácter es unicode. No compatible con fuentes Type1. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Devuelve el mapa de codificación de nombre a código de carácter. Nota: el Código de carácter no es Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de la fuente. |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Decodifica Gid a Unicode. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el ID de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). El ID de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Devuelve GlyphId para unicode. O notdef si la fuente no contiene un glifo para el unicode. El ID del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el ID de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). El ID de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### Ver también

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


