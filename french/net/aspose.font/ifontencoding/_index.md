---
title: "Interface IFontEncoding"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Interface Aspose.Font.IFontEncoding. Définit une interface pour le codage de police"
type: docs
weight: 530
url: /fr/net/aspose.font/ifontencoding/
---
## IFontEncoding interface

Définit une interface pour l'encodage Font.

```csharp
public interface IFontEncoding
```

## Méthodes

| Nom | Description |
| --- | --- |
| [DecodeToGid](../../aspose.font/ifontencoding/decodetogid/)(uint) | Décode un code de caractère et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un numéro unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) class. L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)) class. Remarque : le code de caractère n'est pas nécessairement un Unicode. Le code de caractère est un indice de caractère dans la "table" de codage de police. |
| [DecodeToGidParameterized](../../aspose.font/ifontencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Méthode de décodage paramétrée. Certains types de police peuvent avoir plusieurs algorithmes/cartes de codage. Ainsi, l'interface [`IEncodingParameters`](../iencodingparameters/) est utilisée pour créer des paramètres de codage de police concrets. |
| [Encode](../../aspose.font/ifontencoding/encode/)(uint, uint) | Encode le glyphe. Pour les polices TTF, le charCode est Unicode. |
| [GidToUnicode](../../aspose.font/ifontencoding/gidtounicode/)(GlyphId) | Décode le Gid en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font/ifontencoding/unicodetogid/)(uint) | Décode un Unicode et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un numéro unique pour un glyphe, qui dépend du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) class. L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)) class. |

### Voir aussi

* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


