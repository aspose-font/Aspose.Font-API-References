---
title: "Classe TtfEncoding"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Ttf.TtfEncoding. Représente l'encodage TTF Font"
type: docs
weight: 890
url: /fr/net/aspose.font.ttf/ttfencoding/
---
## TtfEncoding class

Représente l'encodage de la police TTF.

```csharp
public class TtfEncoding : IFontEncoding
```

## Méthodes

| Nom | Description |
| --- | --- |
| [DecodeToGid](../../aspose.font.ttf/ttfencoding/decodetogid/)(uint) | L'implémentation DecodeToGlyphId de la police TTF trouve la table unicode et renvoie l'identifiant du glyphe pour le caractère unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.ttf/ttfencoding/decodetogidparameterized/)(IEncodingParameters, uint) | La version paramétrée permet d'utiliser une table CMap spécifique (pas unicode). |
| [Encode](../../aspose.font.ttf/ttfencoding/encode/)(uint, uint) | Encode le glyphe. Pour les polices TTF, le code caractère est unicode. |
| [GidToUnicode](../../aspose.font.ttf/ttfencoding/gidtounicode/)(GlyphId) | Décode l'identifiant du glyphe en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.ttf/ttfencoding/unicodetogid/)(uint) | Décode un unicode et renvoie l'identifiant du glyphe. |

### Voir aussi

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


