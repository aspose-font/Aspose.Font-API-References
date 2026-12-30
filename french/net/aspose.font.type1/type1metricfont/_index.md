---
title: "Classe Type1MetricFont"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Type1.Type1MetricFont. Implémentation de police métrique Type1. Cette police type1 est créée uniquement à partir des métriques. Les fonctions de récupération des glyphes et d'autres qui nécessitent une vraie police ne sont pas autorisées ; les fonctions non autorisées lèvent l'exception Type1NotSupportedException. Les autres propriétés FontName, Weight, Metrics et Encoding sont utilisées à partir du fichier de métriques."
type: docs
weight: 1520
url: /fr/net/aspose.font.type1/type1metricfont/
---
## Type1MetricFont class

Implémentation de police métrique Type1. Cette police type1 est créée uniquement à partir des métriques. Les fonctions de récupération de glyphes et d’autres qui nécessitent une vraie police ne sont pas autorisées ; les fonctions non autorisées lèvent l’exception Type1NotSupportedException. Les autres propriétés (FontName, Weight, Metrics et Encoding) sont utilisées à partir du fichier de métriques.

```csharp
public class Type1MetricFont : Type1Font
```

## Propriétés

| Nom | Description |
| --- | --- |
| override [Encoding](../../aspose.font.type1/type1metricfont/encoding/) { get; } | L'encodage est défini dans le fichier de métriques. StandardAdobeEncoding: l'encodage est rempli automatiquement. |
| override [FontDefinition](../../aspose.font.type1/type1font/fontdefinition/) { get; } | Obtient la définition de la police. |
| override [FontFamily](../../aspose.font.type1/type1metricfont/fontfamily/) { get; } | Obtient la famille de la police. |
| override [FontName](../../aspose.font.type1/type1metricfont/fontname/) { get; } | Obtient le nom de la police. |
| override [FontNames](../../aspose.font.type1/type1font/fontnames/) { get; } | Obtient les noms de la police. |
| [FontSaver](../../aspose.font/font/fontsaver/) { get; } | Obtient la fonctionnalité d'enregistrement de la police. |
| override [FontStyle](../../aspose.font.type1/type1metricfont/fontstyle/) { get; } | Obtient le style de la police. Il s'agit d'une valeur calculée et représentée dans un type généralisé. |
| override [FontType](../../aspose.font.type1/type1font/fonttype/) { get; } | Obtient le type de police. Renvoie la valeur FontType.Type1. |
| [GlyphAccessor](../../aspose.font/font/glyphaccessor/) { get; } | Accesseur de glyphes de police. Récupère les glyphes et leurs identifiants. |
| override [GlyphIdType](../../aspose.font.type1/type1font/glyphidtype/) { get; } | Spécification du type d'identifiant de glyphe. |
| override [Metrics](../../aspose.font.type1/type1font/metrics/) { get; } | Obtient les métriques de la police. |
| override [NumGlyphs](../../aspose.font.type1/type1metricfont/numglyphs/) { get; } | Obtient le nombre de glyphes dans la police. |
| override [PostscriptNames](../../aspose.font.type1/type1font/postscriptnames/) { get; } | Obtient les noms de police postscript. |
| override [Style](../../aspose.font.type1/type1metricfont/style/) { get; } | Obtient le style de la police. |

## Méthodes

| Nom | Description |
| --- | --- |
| override [Convert](../../aspose.font.type1/type1font/convert/)(FontType) | Convertit la Font en un autre format. |
| virtual [Convert](../../aspose.font/font/convert/)(FontType, ConversionOptions) | Convertit la font en un autre format en utilisant les options de conversion spécifiées. |
| override [GetAllGlyphIds](../../aspose.font.type1/type1metricfont/getallglyphids/)() | Renvoie tous les identifiants de glyphes disponibles dans la police. Non pris en charge pour le type `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid)(GlyphId) | Renvoie le glyphe par identifiant de glyphe. Non pris en charge pour le type `Type1MetricFont`. |
| override [GetGlyphById](../../aspose.font.type1/type1metricfont/getglyphbyid/#getglyphbyid_1)(string) | Renvoie le glyphe par identifiant de glyphe. Non pris en charge pour le type `Type1MetricFont`. |
| [GetGlyphById](../../aspose.font.type1/type1font/getglyphbyid/)(uint) | Renvoie le glyphe par son identifiant. |
| virtual [GetGlyphsForText](../../aspose.font/font/getglyphsfortext/)(string) | Obtient la représentation des glyphes pour le texte. |
| virtual [Save](../../aspose.font/font/save/)(Stream) | Enregistre la Font au format original. |
| virtual [Save](../../aspose.font/font/save/)(string) | Enregistre la Font au format original. |
| [SaveToFormat](../../aspose.font/font/savetoformat/)(Stream, FontSavingFormats) | Enregistre la Font au format spécifié. |

## Exemples

Remarque: si le fichier de métriques définit l'encodage comme "FontSpecific", l'utilisateur doit fournir l'encodage spécifique de la manière suivante:

```csharp
string[] zapfDingbatsEncoding = new string[256] {null, null, ... , "space", "a1", ...};
FontEnvironment.Current.FontSpecificEncodings.RegisterEncoding("ZapfDingbats", zapfDingbatsEncoding);
```

System::ArrayPtr&lt;System::String&gt; zapfDingbatsEncoding = System::MakeArray&lt;System::String&gt;({nullptr, nullptr, ..., u"space", u"a1", ...}); FontEnvironment::get_Current()-&gt;get_FontSpecificEncodings()-&gt;RegisterEncoding(u"ZapfDingbats", zapfDingbatsEncoding);

### Voir aussi

* class [Type1Font](../type1font/)
* namespace [Aspose.Font.Type1](../../aspose.font.type1/)
* assembly [Aspose.Font](../../)


