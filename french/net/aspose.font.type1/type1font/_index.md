---
title: "Classe Type1Font"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Type1.Type1Font. Représente la police Type1."
type: docs
weight: 1500
url: /fr/net/aspose.font.type1/type1font/
---
## Type1Font class

Représente une police Type1.

```csharp
public class Type1Font : Font
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1font/encoding/) { get; } | Obtient l'encodage de la police. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Obtient la définition de la police. |
| override [FontFamily](../../aspose.font.type1/type1font/fontfamily/) { get; set; } | Obtient la famille de polices. Le setter de la famille de polices n'est pas encore implémenté. |
| override [FontName](../../aspose.font.type1/type1font/fontname/) { get; set; } | Obtient le nom de la face de police. Le setter du nom de la face de police n'est pas encore implémenté. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Obtient les noms de la police. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtient la fonctionnalité d'enregistrement de la police. |
| override [FontStyle](../../aspose.font.type1/type1font/fontstyle/) { get; } | Obtient le style de la police. Il s'agit d'une valeur calculée et représentée dans un type généralisé. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Obtient le type de police. Renvoie la valeur FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesseur de glyphes de police. Récupère les glyphes et leurs identifiants. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Spécification du type d'identifiant de glyphe. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Obtient les métriques de la police. |
| override [NumGlyphs](../../aspose.font.type1/type1font/numglyphs/) { get; } | Obtient le nombre de glyphes dans la police. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Obtient les noms de police postscript. |
| override [Style](../../aspose.font.type1/type1font/style/) { get; set; } | Obtient le style de police. Il s'agit d'une chaîne brute fournie par le fichier de police. Le setter du style n'est pas encore implémenté. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/#convert_1)(FontType) | Convertit la Font en un autre format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convertit la font en un autre format en utilisant les options de conversion spécifiées. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1font/getallglyphids/)() | Renvoie un tableau de tous les identifiants de glyphes disponibles dans la police. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe d'une police Type1 peut être une instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| override [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid)(GlyphId) | Renvoie le glyphe par son identifiant. L'identifiant du glyphe est un nombre unique pour un glyphe, dépendant du type de police. L'identifiant de glyphe d'une police Type1 peut être une instance de la classe ([`GlyphStringId`](../../aspose.font/glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font/glyphs/glyphuint32id/)). |
| virtual [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_1)(string) | Renvoie le glyphe par son identifiant. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/#getglyphbyid_2)(uint) | Renvoie le glyphe par son identifiant. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtient la représentation des glyphes pour le texte. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Enregistre la Font au format original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Enregistre la Font au format original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Enregistre la Font au format spécifié. |

### Voir aussi

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


