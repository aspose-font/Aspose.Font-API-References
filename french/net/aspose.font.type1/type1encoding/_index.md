---
title: "Classe Type1Encoding"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Type1.Type1Encoding. Représente l'encodage de police Type1."
type: docs
weight: 1490
url: /fr/net/aspose.font.type1/type1encoding/
---
## Type1Encoding class

Représente l'encodage de police Type1.

```csharp
public class Type1Encoding : IFontEncoding, ISupportsNameAddressing
```

## Méthodes

| Nom | Description |
| --- | --- |
| [DecodeToGid](../../aspose.font.type1/type1encoding/decodetogid/)(uint) | Décode le Gid en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.type1/type1encoding/decodetogidparameterized/)(IEncodingParameters, uint) | Méthode de décodage paramétrée. Non prise en charge pour le type de police Type1. |
| [Encode](../../aspose.font.type1/type1encoding/encode/)(uint, uint) | Encode le glyphe. Pour les polices TTF, le code de caractère est unicode. Non pris en charge pour les types de police Type1. |
| [GetNameToCharCodeIndex](../../aspose.font.type1/type1encoding/getnametocharcodeindex/)() | Renvoie la table de correspondance nom → code caractère. Remarque : le code caractère n'est pas un unicode. Le code caractère est un indice de caractère dans la "table" d'encodage de la police. |
| [GidToUnicode](../../aspose.font.type1/type1encoding/gidtounicode/)(GlyphId) | Décode le Gid en Unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.type1/type1encoding/unicodetogid/)(uint) | Renvoie le GlyphId pour l'unicode. Ou notdef si la police ne contient pas de glyphe pour l'unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |

### Voir aussi

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


