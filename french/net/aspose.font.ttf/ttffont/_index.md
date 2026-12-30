---
title: "Classe TtfFont"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Ttf.TtfFont. Représente la police TrueType TTF"
type: docs
weight: 910
url: /fr/net/aspose.font.ttf/ttffont/
---
## TtfFont class

Représente la police TrueType (TTF).

```csharp
public class TtfFont : Font
```

## Propriétés

| Nom | Description |
| --- | --- |
| virtual [CffFont](../../aspose.font.ttf/ttffont/cfffont/) { get; } | Obtient la police CFF si présente. |
| override [Encoding](../../aspose.font.ttf/ttffont/encoding/) { get; } | Obtient l'encodage de la police. |
| override [FontDefinition](../../aspose.font.ttf/ttffont/fontdefinition/) { get; } | Obtient la définition de la police. |
| override [FontFamily](../../aspose.font.ttf/ttffont/fontfamily/) { get; set; } | Obtient ou définit la famille de la police. |
| override [FontName](../../aspose.font.ttf/ttffont/fontname/) { get; set; } | Obtient ou définit le nom de la police. |
| override [FontNames](../../aspose.font.ttf/ttffont/fontnames/) { get; } | Obtient les noms de la police. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtient la fonctionnalité d'enregistrement de la police. |
| override [FontStyle](../../aspose.font.ttf/ttffont/fontstyle/) { get; } | Obtient le style de la police. Il s'agit d'une valeur calculée et représentée dans un type généralisé. |
| override [FontType](../../aspose.font.ttf/ttffont/fonttype/) { get; } | Obtient le type de la police. Retourne la valeur FontType.TTF. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesseur de glyphes de police. Récupère les glyphes et leurs identifiants. |
| override [GlyphIdType](../../aspose.font.ttf/ttffont/glyphidtype/) { get; } | Obtient la spécification du type d'identifiant de glyphe. |
| [IsSymbolic](../../aspose.font.ttf/ttffont/issymbolic/) { get; } | Retourne vrai si la police est symbolique. |
| override [Metrics](../../aspose.font.ttf/ttffont/metrics/) { get; } | Obtient les métriques de la police. |
| override [NumGlyphs](../../aspose.font.ttf/ttffont/numglyphs/) { get; } | Obtient le nombre de glyphes dans la police. |
| override [PostscriptNames](../../aspose.font.ttf/ttffont/postscriptnames/) { get; } | Obtient les noms de la police Postscript. |
| override [Style](../../aspose.font.ttf/ttffont/style/) { get; set; } | Obtient ou définit le style de la police. Il s'agit d'une chaîne brute fournie par le fichier de police. |
| virtual [TtfTables](../../aspose.font.ttf/ttffont/ttftables/) { get; } | Obtient les tables TTF. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert_2)(FontType) | Convertit la Font en un autre format. |
| override [Convert](../../aspose.font.ttf/ttffont/convert/#convert)(FontType, ConversionOptions) | Convertit la font en un autre format en utilisant les options de conversion spécifiées. |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_3)(FontType, ICollection&lt;uint&gt;) | Convertit la Font en un autre format avec un jeu de caractères limité |
| [Convert](../../aspose.font.ttf/ttffont/convert/#convert_1)(FontType, ICollection&lt;uint&gt;, ConversionOptions) | Convertit la font en un autre format avec un jeu de caractères limité en utilisant les options de conversion spécifiées. |
| override [GetAllGlyphIds](../../aspose.font.ttf/ttffont/getallglyphids/)() | Renvoie un tableau de tous les identifiants de glyphes disponibles dans la Font. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe de la Font TTF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les Fonts TTF via le mappage de la table Post. Dans le cas d'une Font CFF, les structures CFF sont utilisées pour adresser les glyphes par nom. |
| override [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid)(GlyphId) | Renvoie le glyphe par son identifiant. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe de la Font TTF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les Fonts TTF via le mappage de la table Post. Dans le cas d'une Font CFF, les structures CFF sont utilisées pour adresser les glyphes par nom. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_1)(string) | Renvoie le glyphe par son nom. L'adressage des glyphes par nom (chaîne) est pris en charge pour les fonts TTF via le mappage de la table Post. Dans le cas d'une Font CFF, les structures CFF sont utilisées pour adresser les glyphes par nom. |
| [GetGlyphById](../../aspose.font.ttf/ttffont/getglyphbyid/#getglyphbyid_2)(uint) | Renvoie le glyphe par son identifiant. |
| virtual [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid)(GlyphId, GlyphIdList) | Obtient un glyphe par l'identifiant de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. L'identifiant de glyphe est un nombre unique pour un glyphe, qui dépend du type de police. L'identifiant de glyphe de la Font TTF peut être une instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)) ou de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). L'adressage des glyphes par nom (chaîne) est pris en charge pour les Fonts TTF via le mappage de la table Post. Dans le cas d'une Font CFF, les structures CFF sont utilisées pour adresser les glyphes par nom. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_1)(string, GlyphIdList) | Obtient un glyphe par le nom de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. |
| [GetGlyphComponentsById](../../aspose.font.ttf/ttffont/getglyphcomponentsbyid/#getglyphcomponentsbyid_2)(uint, GlyphIdList) | Obtient un glyphe par l'index de glyphe fourni et remplit la liste d'identifiants de glyphes fournie avec les composants de ce glyphe. |
| override [GetGlyphsForText](../../aspose.font.ttf/ttffont/getglyphsfortext/)(string) | Obtenir la représentation des glyphes pour le texte. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Enregistre la Font au format original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Enregistre la Font au format original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Enregistre la Font au format spécifié. |

### Voir aussi

* class [Font](../../aspose.font/font/)
* namespace [Aspose.Font.Ttf](../../aspose.font.ttf/)
* assembly [Aspose.Font](../../)


