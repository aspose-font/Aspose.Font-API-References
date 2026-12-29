---
title: "Classe CffEncoding"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Cff.CffEncoding. Représente l'encodage de la police CFF"
type: docs
weight: 20
url: /fr/net/aspose.font.cff/cffencoding/
---
## CffEncoding class

Représente le codage de police CFF.

```csharp
public class CffEncoding : IFontEncoding, ISupportsNameAddressing
```

## Méthodes

| Nom | Description |
| --- | --- |
| [DecodeToGid](../../aspose.font.cff/cffencoding/decodetogid/)(uint) | Obtient le Gid pour le charCode fourni. Cette méthode est conçue pour les CFF CIDFonts, où le charCode doit être une valeur CID valide. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [DecodeToGidParameterized](../../aspose.font.cff/cffencoding/decodetogidparameterized/)(IEncodingParameters, uint) | Méthode de décodage paramétrée. Non prise en charge pour le type de police CFF. |
| [Encode](../../aspose.font.cff/cffencoding/encode/)(uint, uint) | Encode le glyphe. Non pris en charge pour les types de police CFF. |
| [GetNameToCharCodeIndex](../../aspose.font.cff/cffencoding/getnametocharcodeindex/)() | Renvoie la table de correspondance nom → code caractère. Remarque : le code caractère n'est pas un unicode. Le code caractère est un indice de caractère dans la "table" d'encodage de la police. |
| [GetNameToGidIndex](../../aspose.font.cff/cffencoding/getnametogidindex/)() | Renvoie la table de correspondance nom → code caractère. Remarque : le code caractère n'est pas un unicode. Le code caractère est un indice de caractère dans la "table" d'encodage de la police. |
| [GetNameToSidIndex](../../aspose.font.cff/cffencoding/getnametosidindex/)() | Renvoie la table de correspondance nom → code caractère. Remarque : le code caractère n'est pas un unicode. Le code caractère est un indice de caractère dans la "table" d'encodage de la police. |
| [GetSidName](../../aspose.font.cff/cffencoding/getsidname/)(int) | Obtient le nom pour le SID spécifié. |
| [GidToUnicode](../../aspose.font.cff/cffencoding/gidtounicode/)(GlyphId) | Décode le Gid en unicode. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [UnicodeToGid](../../aspose.font.cff/cffencoding/unicodetogid/)(uint) | Décode un unicode et renvoie l'identifiant du glyphe. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |

### Voir aussi

* interface [IFontEncoding](../../aspose.font/ifontencoding/)
* interface [ISupportsNameAddressing](../../aspose.font/isupportsnameaddressing/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


