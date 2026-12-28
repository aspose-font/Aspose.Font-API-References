---
title: "Clase GlyphId"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Clase Aspose.Font.Glyphs.GlyphId. Representa los IDs de glifo disponibles en la fuente. El ID de glifo es un número único para un glifo que depende del tipo de fuente. Por ejemplo, el ID de Type1 es un nombre de glifo, instancia de la clase GlyphStringId. El ID de TTF es un índice entero, instancia de la clase GlyphUInt32Id."
type: docs
weight: 440
url: /es/net/aspose.font.glyphs/glyphid/
---
## GlyphId class

Representa los IDs de glifo, disponibles en la fuente. El ID de glifo es un número único para un glifo, que depende del tipo de fuente. Por ejemplo: el ID de Type1 es un nombre de glifo, instancia de la clase ([`GlyphStringId`](../glyphstringid/)). El ID de TTF es un índice entero, instancia de la clase ([`GlyphUInt32Id`](../glyphuint32id/)).

```csharp
public abstract class GlyphId
```

## Métodos

| Nombre | Descripción |
| --- | --- |
| override [Equals](../../aspose.font.glyphs/glyphid/equals/)(object) | Devuelve true si dos IDs de glifo no son iguales. |
| abstract [GetHashCode](../../aspose.font.glyphs/glyphid/gethashcode/)() | Devuelve el código hash del objeto. |
| virtual [ToGlyphStringId](../../aspose.font.glyphs/glyphid/toglyphstringid/)() | Conversión virtual a GlyphUInt32Id. GlyphUInt32Id sobrescribe para devolver la instancia. |
| virtual [ToGlyphUInt32Id](../../aspose.font.glyphs/glyphid/toglyphuint32id/)() | Conversión virtual a GlyphUInt32Id. GlyphUInt32Id sobrescribe para devolver la instancia. |
| abstract [ToString](../../aspose.font.glyphs/glyphid/tostring/)() | Devuelve la representación en cadena del ID del glifo. |
| [operator ==](../../aspose.font.glyphs/glyphid/op_equality/) | Devuelve true si dos IDs de glifo son iguales. |
| [operator !=](../../aspose.font.glyphs/glyphid/op_inequality/) | Devuelve true si dos IDs de glifo no son iguales. |

### Ver también

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


