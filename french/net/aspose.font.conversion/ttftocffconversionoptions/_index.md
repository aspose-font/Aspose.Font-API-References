---
title: "Classe TtfToCffConversionOptions"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Conversion.TtfToCffConversionOptions. Représente les options de conversion d’une police TrueType au format CFF."
type: docs
weight: 180
url: /fr/net/aspose.font.conversion/ttftocffconversionoptions/
---
## TtfToCffConversionOptions class

Représente les options de conversion d'une police TrueType au format CFF.

```csharp
public class TtfToCffConversionOptions : ConversionOptions
```

## Constructeurs

| Nom | Description |
| --- | --- |
| [TtfToCffConversionOptions](ttftocffconversionoptions/)() | Le constructeur par défaut. |

## Propriétés

| Nom | Description |
| --- | --- |
| [CffFontName](../../aspose.font.conversion/ttftocffconversionoptions/cfffontname/) { get; set; } | Spécifie le nom de la police CFF créée lors de la conversion d’une police TrueType en CFF. Si vide, le nom de la police TrueType d’origine est utilisé. |
| [GenerateCIDKeyedFont](../../aspose.font.conversion/ttftocffconversionoptions/generatecidkeyedfont/) { get; set; } | Spécifie s’il faut générer une police CFF à index CID lors de la conversion d’une police TrueType en CFF. Si `true`, une police CFF à index CID est générée, permettant de conserver jusqu’à 65 535 glyphes de la police TrueType d’origine, mais sans informations d’encodage. Si `false`, une police CFF standard est générée, permettant de conserver les informations d’encodage, mais limitant le nombre de glyphes encodés à 255. La valeur par défaut est true. |
| [Ordering](../../aspose.font.conversion/ttftocffconversionoptions/ordering/) { get; set; } | Spécifie le composant Ordering de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à index CID générée. Cette valeur n’est utilisée que lorsque [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) est définie sur `true`. La valeur par défaut est "Identity". |
| [Registry](../../aspose.font.conversion/ttftocffconversionoptions/registry/) { get; set; } | Spécifie le composant Registry de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à index CID générée. Cette valeur n’est utilisée que lorsque [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) est définie sur `true`. La valeur par défaut est "Adobe". |
| [Supplement](../../aspose.font.conversion/ttftocffconversionoptions/supplement/) { get; set; } | Spécifie le composant Supplement de l’opérateur ROS (Registry, Ordering, Supplement) pour la police CFF à index CID générée. Cette valeur n’est utilisée que lorsque [`GenerateCIDKeyedFont`](./generatecidkeyedfont/) est définie sur `true`. La valeur par défaut est 0. |
| [UpdateStringsStrategy](../../aspose.font.conversion/ttftocffconversionoptions/updatestringsstrategy/) { get; set; } | Stratégie utilisée pour mettre à jour les chaînes dans la structure CFF String INDEX lors de la conversion d’une police du format TTF vers CFF. L’option SearchForDuplicates est utilisée par défaut. |

### Voir aussi

* class [ConversionOptions](../conversionoptions/)
* namespace [Aspose.Font.Conversion](../../aspose.font.conversion/)
* assembly [Aspose.Font](../../)


