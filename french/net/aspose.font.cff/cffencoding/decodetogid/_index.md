---
title: "CffEncoding.DecodeToGid"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode CffEncoding. Obtient le Gid pour le charCode fourni. Cette méthode est conçue pour les CFF CIDFonts où le charCode doit être une valeur CID valide. L'identifiant du glyphe est un nombre unique pour un glyphe dépendant du type de police. L'identifiant de glyphe CFF Font peut être une instance de la classe GlyphStringId ou de la classe GlyphUInt32Id."
type: docs
weight: 10
url: /fr/net/aspose.font.cff/cffencoding/decodetogid/
---
## CffEncoding.DecodeToGid method

Obtient le Gid pour le charCode fourni. Cette méthode est conçue pour les CFF CIDFonts, où le charCode doit être une valeur CID valide. L'identifiant du glyphe est un nombre unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe CFF Font peut être une instance de la classe ([`GlyphStringId`](../../../aspose.font/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../../aspose.font/glyphuint32id/)).

```csharp
public GlyphId DecodeToGid(uint charCode)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| charCode | UInt32 | Code caractère (CID) pour obtenir l'identifiant du glyphe. |

### Valeur de retour

Identifiant du glyphe lié au CID passé.

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* class [CffEncoding](../)
* namespace [Aspose.Font.Cff](../../../aspose.font.cff/)
* assembly [Aspose.Font](../../../)


