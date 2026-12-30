---
title: "IFontEncoding.DecodeToGid"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IFontEncoding. Decodifica un código de carácter y devuelve el id del glifo. El id del glifo es un número único para un glifo que depende del tipo de fuente. Por ejemplo, el id de Type1 es un nombre de glifo, instancia de la clase GlyphStringId. El id de TTF es un índice entero, instancia de la clase GlyphUInt32Id. Nota: el código de carácter no es necesariamente un unicode. El código de carácter es un índice de carácter en la tabla de codificación de la fuente."
type: docs
weight: 10
url: /es/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Decodifica un código de carácter y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../../aspose.font/glyphuint32id/)). Nota: el código de carácter no es necesariamente un unicode. El código de carácter es un índice de carácter en la "tabla" de codificación de la fuente.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| charCode | UInt32 | Código de carácter para obtener el identificador de glifo. |

### Valor devuelto

Identificador de glifo relacionado con el charCode proporcionado.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


