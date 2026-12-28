---
title: "IFontEncoding.GidToUnicode"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IFontEncoding. Decodifica Gid a Unicode. El id del glifo es un número único para un glifo que depende del tipo de fuente. Por ejemplo, el id de Type1 es una instancia de nombre de glifo de la clase GlyphStringId. El id de TTF es una instancia de índice entero de la clase GlyphUInt32Id"
type: docs
weight: 40
url: /es/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Decodifica Gid a unicode. Glyph id es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)). El id de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| gid | GlyphId | Identificador de glifo del símbolo a decodificar. |

### Valor devuelto

Valor Unicode relacionado con el id de glifo proporcionado.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


