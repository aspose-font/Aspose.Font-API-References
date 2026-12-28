---
title: "Classe GlyphId"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Glyphs.GlyphId. Représente les ID de glyphe disponibles dans la police. L'ID de glyphe est un numéro unique pour un glyphe qui dépend du type de police. Par exemple, l'ID des Type1 est un nom de glyphe, instance de la classe GlyphStringId. L'ID des TTF est un indice entier, instance de la classe GlyphUInt32Id."
type: docs
weight: 440
url: /fr/net/aspose.font.glyphs/glyphid/
---
## GlyphId class

Représente les ID de glyphe, disponibles dans la police. L'ID de glyphe est un numéro unique pour un glyphe, qui dépend du type de police. Par exemple : l'ID du Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../glyphstringid/)). L'ID du TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../glyphuint32id/)).

```csharp
public abstract class GlyphId
```

## Méthodes

| Nom | Description |
| --- | --- |
| override [Equals](../../aspose.font.glyphs/glyphid/equals/)(object) | Renvoie vrai si deux ID de glyphe ne sont pas égaux. |
| abstract [GetHashCode](../../aspose.font.glyphs/glyphid/gethashcode/)() | Renvoie le code de hachage de l'objet. |
| virtual [ToGlyphStringId](../../aspose.font.glyphs/glyphid/toglyphstringid/)() | Conversion virtuelle en GlyphUInt32Id. GlyphUInt32Id surcharge pour renvoyer l'instance. |
| virtual [ToGlyphUInt32Id](../../aspose.font.glyphs/glyphid/toglyphuint32id/)() | Conversion virtuelle en GlyphUInt32Id. GlyphUInt32Id surcharge pour renvoyer l'instance. |
| abstract [ToString](../../aspose.font.glyphs/glyphid/tostring/)() | Renvoie la représentation sous forme de chaîne de l'ID du glyphe. |
| [operator ==](../../aspose.font.glyphs/glyphid/op_equality/) | Renvoie vrai si deux ID de glyphe sont égaux. |
| [operator !=](../../aspose.font.glyphs/glyphid/op_inequality/) | Renvoie vrai si deux ID de glyphe ne sont pas égaux. |

### Voir aussi

* namespace [Aspose.Font.Glyphs](../../aspose.font.glyphs/)
* assembly [Aspose.Font](../../)


