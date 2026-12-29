---
title: "Clase CffEncoding"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Cff.CffEncoding. Representa la codificación de fuentes CFF"
type: docs
weight: 20
url: /es/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Representa la codificación de fuente CFF.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Obtiene el Gid para el charCode proporcionado. Este método está diseñado para CFF CIDFonts, donde charCode debe ser un valor CID válido. El id del glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente CFF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Método de decodificación parametrizado. No compatible con el tipo de fuente CFF. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Codifica el glifo. No compatible con los tipos de fuente CFF. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Devuelve el mapa de codificación de nombre a código de carácter. Nota: el código de carácter no es Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de la fuente. |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Devuelve el mapa de codificación de nombre a código de carácter. Nota: el Código de carácter no es Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de la fuente. |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Devuelve el mapa de codificación de nombre a código de carácter. Nota: el Código de carácter no es Unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de la fuente. |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Obtiene el nombre para el SID especificado. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Decodifica Gid a Unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente CFF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Decodifica un Unicode y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo de una fuente CFF puede ser una instancia de la clase ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### Ver también

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


