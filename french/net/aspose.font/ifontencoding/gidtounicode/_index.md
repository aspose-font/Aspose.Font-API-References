---
title: "IFontEncoding.GidToUnicode"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontEncoding. Décode Gid en Unicode. L'identifiant du glyphe est un nombre unique pour un glyphe qui dépend du type de police. Par exemple, l'identifiant des Type1 est une instance de nom de glyphe de la classe GlyphStringId. L'identifiant des TTF est une instance d'index entier de la classe GlyphUInt32Id."
type: docs
weight: 40
url: /fr/net/aspose.font/ifontencoding/gidtounicode/
---
## IFontEncoding.GidToUnicode method

Décode Gid en unicode. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant du Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../../aspose.font/glyphs/glyphstringid/)). L'identifiant du TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphs/glyphuint32id/)).

```csharp
public uint GidToUnicode(GlyphId gid)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| gid | GlyphId | Identifiant du glyphe du symbole à décoder. |

### Valeur de retour

Valeur Unicode liée à l'identifiant du glyphe fourni.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontEncoding](../)
* namespace [Aspose.Font](../../../aspose.font/)
* assembly [Aspose.Font](../../../)


