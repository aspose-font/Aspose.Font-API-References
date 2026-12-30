---
title: "Clase TtfEncoding"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Ttf.TtfEncoding. Representa la codificación de fuentes TTF"
type: docs
weight: 890
url: /es/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Representa la codificación de la fuente TTF.

```csharp
public class TtfEncoding : IFontEncoding
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | La implementación DecodeToGlyphId de la fuente TTF busca la tabla unicode y devuelve el id del glifo para el carácter unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | La versión parametrizada permite usar una tabla CMap específica (no unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Codifica el glifo. Para fuentes TTF el código de carácter es unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Decodifica el id del glifo a unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Decodifica un unicode y devuelve el id del glifo. |

### Ver también

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


