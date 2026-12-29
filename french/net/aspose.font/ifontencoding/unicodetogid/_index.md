---
title: "IFontEncoding.UnicodeToGid"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontEncoding. Décode un unicode et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe qui dépend du type de police. Par exemple, l'identifiant des Type1 est un nom de glyphe, instance de la classe GlyphStringId. L'identifiant des TTF est un indice entier, instance de la classe GlyphUInt32Id."
type: docs
weight: 50
url: /fr/net/aspose.font/ifontencoding/unicodetogid/
---
## IFontEncoding.UnicodeToGid method

Décode un unicode et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant d'un Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../../aspose.font.glyphs/glyphstringid/)). L'identifiant d'un TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../../aspose.font.glyphs/glyphuint32id/)).

```csharp
public GlyphId UnicodeToGid(uint unicode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| unicode | UInt32 | Unicode pour obtenir l'identifiant du glyphe. |

### Valeur de retour

Identifiant du glyphe lié à l'Unicode fourni.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


