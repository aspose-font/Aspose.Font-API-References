---
title: "IFontEncoding.UnicodeToGid"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IFontEncoding. Decodifica un unicode y devuelve el id del glifo. El id del glifo es un número único para un glifo que depende del tipo de fuente. Por ejemplo, el id de Type1 es un nombre de glifo, instancia de la clase GlyphStringId. El id de TTF es un índice entero, instancia de la clase GlyphUInt32Id."
type: docs
weight: 50
url: /es/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Decodifica un unicode y devuelve el id del glifo. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../../aspose.font/glyphuint32id/)).

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| unicode | UInt32 | Unicode para obtener el identificador de glifo. |

### Valor devuelto

Identificador de glifo relacionado con el unicode proporcionado.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


