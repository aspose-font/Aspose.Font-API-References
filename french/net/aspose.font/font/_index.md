---
title: "Classe Font"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Font. Représente la classe de police de base"
type: docs
weight: 310
url: /fr/net/aspose.font/font/
---
## Font class

Représente la classe de police de base.

```csharp
public abstract class Font : IFont, IFontSaver, IGlyphAccessor
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [Encoding](../../aspose.font/font/encoding/) { get; } | Obtient l'encodage de la police. |
| abstract [FontDefinition](../../aspose.font/font/fontdefinition/) { get; } | Obtient la définition de la police. |
| abstract [FontFamily](../../aspose.font/font/fontfamily/) { get; set; } | Obtient ou définit la famille de la police. |
| abstract [FontName](../../aspose.font/font/fontname/) { get; set; } | Obtient ou définit le nom de la police. |
| abstract [FontNames](../../aspose.font/font/fontnames/) { get; } | Obtient les noms de la police. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtient la fonctionnalité d'enregistrement de la police. |
| abstract [FontStyle](../../aspose.font/font/fontstyle/) { get; } | Obtient le style de la police. Il s'agit d'une valeur calculée et représentée dans un type généralisé. |
| abstract [FontType](../../aspose.font/font/fonttype/) { get; } | Obtient le type de Font. Type1, TrueType, etc. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesseur de glyphes de police. Récupère les glyphes et leurs identifiants. |
| abstract [GlyphIdType](../../aspose.font/font/glyphidtype/) { get; } | Spécification du type d'identifiant de glyphe. Pour les consommateurs qui ont besoin de connaître le vrai type de 'bytes[]'. |
| abstract [Metrics](../../aspose.font/font/metrics/) { get; } | Obtient les métriques de la police. |
| abstract [NumGlyphs](../../aspose.font/font/numglyphs/) { get; } | Obtient le nombre de glyphes dans la police. |
| abstract [PostscriptNames](../../aspose.font/font/postscriptnames/) { get; } | Obtient les noms de police postscript. |
| abstract [Style](../../aspose.font/font/style/) { get; set; } | Obtient ou définit le style de la police. Il s'agit d'une chaîne brute fournie par le fichier de police. |

## Méthodes

| Nom | Description |
| --- | --- |
| static [Open](../../aspose.font/font/open/#open_3)(FontDefinition) | Ouvre une police en utilisant l'objet FontDefinition. |
| static [Open](../../aspose.font/font/open/#open_1)(FontType, byte[]) | Ouvre une police en utilisant le type de police et le tableau d'octets des données de police. |
| static [Open](../../aspose.font/font/open/#open)(FontType, StreamSource) | Ouvre une police en utilisant le type de police et la source du flux. |
| static [Open](../../aspose.font/font/open/#open_2)(FontType, string) | Ouvre une police en utilisant le type de police et le nom du fichier de police. |
| abstract [Convert](../../aspose.font/font/convert/#convert_1)(FontType) | Convertit la Font en un autre format. |
| virtual [Convert](../../aspose.font/font/convert/#convert)(FontType, ConversionOptions) | Convertit la font en un autre format en utilisant les options de conversion spécifiées. |
| abstract [GetAllGlyphIds](../../aspose.font/font/getallglyphids/)() | Renvoie tous les identifiants de glyphes, disponibles dans la Font. L'identifiant de glyphe est un numéro unique pour un glyphe, dépendant du type de police. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| abstract [GetGlyphById](../../aspose.font/font/getglyphbyid/)(GlyphId) | Renvoie le glyphe par son identifiant. L'identifiant de glyphe est un numéro unique pour un glyphe, dépendant du type de police. GlyphId – objet dérivé. Par exemple : l'identifiant de Type1 est un nom de glyphe, instance de la classe ([`GlyphStringId`](../../aspose.font.glyphs/glyphstringid/)). L'identifiant de TTF est un indice entier, instance de la classe ([`GlyphUInt32Id`](../../aspose.font.glyphs/glyphuint32id/)). |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtient la représentation des glyphes pour le texte. |
| virtual [Save](../../aspose.font/font/save/#save)(Stream) | Enregistre la Font au format original. |
| virtual [Save](../../aspose.font/font/save/#save_1)(string) | Enregistre la Font au format original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Enregistre la Font au format spécifié. |

### Voir aussi

* interface [IFont](../ifont/)
* interface [IFontSaver](../ifontsaver/)
* interface [IGlyphAccessor](../../aspose.font.glyphs/iglyphaccessor/)
* namespace [Aspose.Font](../../aspose.font/)
* assembly [Aspose.Font](../../)


