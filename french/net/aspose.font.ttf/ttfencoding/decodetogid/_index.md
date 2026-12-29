---
title: "TtfEncoding.DecodeToGid"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode TtfEncoding. L'implémentation DecodeToGlyphId des polices TTF trouve la table Unicode et renvoie l'identifiant du glyphe pour le caractère Unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple, l'identifiant de Type1 est un nom de glyphe, instance de la classe GlyphStringId. L'identifiant de TTF est un indice entier, instance de la classe GlyphUInt32Id."
type: docs
weight: 10
url: /fr/net/aspose.font.ttf/ttfencoding/decodetogid/
---
## TtfEncoding.DecodeToGid method

Implémentation DecodeToGlyphId de la police TTF trouve la table Unicode et renvoie l'identifiant du glyphe pour le caractère Unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public GlyphId DecodeToGid(uint unicode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| unicode | UInt32 | Code de caractère pour obtenir l'identifiant du glyphe. |

### Valeur de retour

Identifiant du glyphe lié au code de caractère fourni.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [TtfEncoding](../)
* namespace [Aspose.Font.Ttf](../../../aspose.font.ttf/)
* assembly [Aspose.Font](../../../)


