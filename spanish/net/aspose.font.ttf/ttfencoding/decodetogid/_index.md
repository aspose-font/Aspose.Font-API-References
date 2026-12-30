---
title: "TtfEncoding.DecodeToGid"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método TtfEncoding. La implementación DecodeToGlyphId de fuentes TTF busca la tabla unicode y devuelve el id del glifo para el carácter unicode. El id del glifo es un número único para un glifo que depende del tipo de fuente. Por ejemplo, el id de Type1 es un nombre de glifo instancia de la clase GlyphStringId. El id de TTF es un índice entero instancia de la clase GlyphUInt32Id."
type: docs
weight: 10
url: /es/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

La implementación DecodeToGlyphId de la fuente TTF busca la tabla unicode y devuelve el id del glifo para el carácter unicode. El id del glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el id de Type1 es un nombre de glifo, instancia de ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) clase. El id de TTF es un índice entero, instancia de ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)) clase.

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| unicode | UInt32 | Código de carácter para obtener el identificador de glifo. |

### Valor devuelto

Identificador de glifo relacionado con el código de carácter proporcionado.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


