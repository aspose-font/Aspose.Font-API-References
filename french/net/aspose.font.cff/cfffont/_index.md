---
title: "Classe CffFont"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Cff.CffFont. Représente le format Compact Font Format CFF"
type: docs
weight: 30
url: /fr/net/aspose.font.cff/cfffont/
---
## CffFont class

Représente le format de police compact (CFF).

```csharp
public class CffFont : Font
```

## Propriétés

| Nom | Description |
| --- | --- |
| [CommonFontsSettings](../../aspose.font.cff/cfffont/commonfontssettings/) { get; set; } | Obtient/definit les paramètres communs aux polices CFF. Ces paramètres sont utilisés dans différents scénarios et peuvent être modifiés pour chaque police individuelle. |
| override [Encoding](../../aspose.font.cff/cfffont/encoding/) { get; } | Obtient l'encodage de la police. |
| override [FontDefinition](../../aspose.font.cff/cfffont/fontdefinition/) { get; } | Obtient la définition de la police. |
| override [FontFamily](../../aspose.font.cff/cfffont/fontfamily/) { get; set; } | Obtient la famille de polices. Le setter de la famille de polices n'est pas encore implémenté. |
| override [FontName](../../aspose.font.cff/cfffont/fontname/) { get; set; } | Obtient ou définit le nom du style de police. |
| override [FontNames](../../aspose.font.cff/cfffont/fontnames/) { get; } | Obtenir les noms de police. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtient la fonctionnalité d'enregistrement de la police. |
| override [FontStyle](../../aspose.font.cff/cfffont/fontstyle/) { get; } | Obtient le style de la police. Il s'agit d'une valeur calculée et représentée dans un type généralisé. |
| override [FontType](../../aspose.font.cff/cfffont/fonttype/) { get; } | Obtient le type de police. Retourne la valeur FontType.CFF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesseur de glyphes de police. Récupère les glyphes et leurs identifiants. |
| override [GlyphIdType](../../aspose.font.cff/cfffont/glyphidtype/) { get; } | Obtient la spécification du type d'identifiant de glyphe. |
| [IsCidKeyedFont](../../aspose.font.cff/cfffont/iscidkeyedfont/) { get; } | Obtient la valeur indiquant que la police est cid-keyed. |
| override [Metrics](../../aspose.font.cff/cfffont/metrics/) { get; } | Obtient les métriques de la police. |
| override [NumGlyphs](../../aspose.font.cff/cfffont/numglyphs/) { get; } | Obtient le nombre de glyphes dans la police. |
| override [PostscriptNames](../../aspose.font.cff/cfffont/postscriptnames/) { get; } | Obtient les noms de police postscript. |
| override [Style](../../aspose.font.cff/cfffont/style/) { get; set; } | Obtient ou définit le style de police. Il s'agit d'une valeur de chaîne brute fournie par le fichier de police. |
| [TopDictDataProvider](../../aspose.font.cff/cfffont/topdictdataprovider/) { get; } | Obtient l'accesseur pour le premier DICT de niveau supérieur dans la structure Top DICT INDEX. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Convert](../../aspose.font.cff/cfffont/convert/#convert_1)(FontType) | Convertit la Font en un autre format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convertit la font en un autre format en utilisant les options de conversion spécifiées. |
| override [GetAllGlyphIds](../../aspose.font.cff/cfffont/getallglyphids/)() | Renvoie un tableau de tous les identifiants de glyphes, disponibles dans la police. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid)(GlyphId) | Renvoie le glyphe par identifiant de glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe CFF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_1)(string) | Renvoie le glyphe par nom de glyphe. |
| [GetGlyphById](../../aspose.font.cff/cfffont/getglyphbyid/#getglyphbyid_2)(uint) | Renvoie le glyphe par son identifiant. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtient la représentation des glyphes pour le texte. |
| [GetIndexDataProvider](../../aspose.font.cff/cfffont/getindexdataprovider/)(CffIndexProviderType) | Obtient le fournisseur pour le type de structure CFF INDEX spécifié. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Enregistre la Font au format original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Enregistre la Font au format original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Enregistre la Font au format spécifié. |

### Voir aussi

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Cff](../../aspose.font.cff/)
* assembly [Aspose.Font](../../)


