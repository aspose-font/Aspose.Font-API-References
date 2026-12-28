---
title: "CffEncoding.DecodeToGid"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "CffEncoding method. Obtiene el Gid para el charCode proporcionado. Este método está diseñado para CFF CIDFonts donde charCode debe ser un valor CID válido. El id del glifo es un número único para un glifo que depende del tipo de fuente. El id de glifo CFF Font puede ser una instancia de la clase GlyphStringId o de la clase GlyphUInt32Id."
type: docs
weight: 10
url: /es/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Obtiene el Gid para el charCode proporcionado. Este método está diseñado para CFF CIDFonts, donde charCode debe ser un valor CID válido. El id del glifo es un número único para un glifo, que depende del tipo de fuente. El id de glifo CFF Font puede ser una instancia de la clase ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)) o de la clase ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| charCode | UInt32 | Código de carácter (CID) para obtener el identificador de glifo. |

### Valor devuelto

Identificador de glifo relacionado con CID pasado.

### Ver también

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


