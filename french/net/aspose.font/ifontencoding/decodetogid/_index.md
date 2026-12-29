---
title: "IFontEncoding.DecodeToGid"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontEncoding. Décode un code caractère et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe qui dépend du type de police. Par exemple, l'identifiant des Type1 est un nom de glyphe, instance de la classe GlyphStringId. L'identifiant des TTF est un indice entier, instance de la classe GlyphUInt32Id. Remarque : le code caractère n'est pas forcément un unicode. Le code caractère est un indice de caractère dans la table d'encodage de la police."
type: docs
weight: 10
url: /fr/net/aspose.font/ifontencoding/decodetogid/
---
## IFontEncoding.DecodeToGid method

Décode un code caractère et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant d'un Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../../aspose.font/glyphstringid/)). L'identifiant d'un TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphuint32id/)). Remarque : le code caractère n'est pas forcément un unicode. Le code caractère est un indice de caractère dans la \"table\" d'encodage de la police.

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| charCode | UInt32 | Code de caractère pour obtenir l'identifiant du glyphe. |

### Valeur de retour

Identifiant du glyphe lié au charCode fourni.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


