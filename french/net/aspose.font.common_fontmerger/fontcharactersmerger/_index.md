---
title: "Classe FontCharactersMerger"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Classe Aspose.Font.Common_FontMerger.FontCharactersMerger. Déclare la fonctionnalité de fusion de polices de différents types. Une paire de polices est nécessaire pour l’opération de fusion. Une police de cette paire est considérée comme principale. Cela signifie que de nombreuses caractéristiques de la police fusionnée finale, telles que la structure d’encodage des métriques et d’autres, seront prises de cette police principale. L’autre police de la paire, secondaire, fournit uniquement les glyphes pour la police fusionnée finale."
type: docs
weight: 150
url: /fr/net/aspose.font.common_fontmerger/fontcharactersmerger/
---
## FontCharactersMerger class

Déclare la fonctionnalité de fusion de polices de différents types. Une paire de polices est nécessaire pour l'opération de fusion. Une police de cette paire est considérée comme principale. Cela signifie que de nombreuses caractéristiques liées à la police fusionnée finale, telles que les métriques, la structure d'encodage et d'autres, seront prises de cette police principale. L'autre police de la paire (secondaire) fournit uniquement les glyphes pour la police fusionnée finale.

```csharp
public abstract class FontCharactersMerger
```

## Propriétés

| Nom | Description |
| --- | --- |
| abstract [PrimaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/primaryfont/) { get; } | Obtient la police principale. |
| abstract [SecondaryFont](../../aspose.font.common_fontmerger/fontcharactersmerger/secondaryfont/) { get; } | Obtient la police secondaire. |

## Méthodes

| Nom | Description |
| --- | --- |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts)(GlyphId[], GlyphId[], string) | Fusionne les polices en fonction des listes de glyphes fournies. Recherche un code de caractère pour chaque glyphe fourni et ajoute le code de caractère trouvé avec le glyphe correspondant dans la nouvelle police résultante. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_1)(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) | Cette version de méthode est conçue pour les cas où vous souhaitez définir explicitement les codes de caractères pour les glyphes dans la police résultante. Il n'est pas obligatoire que le code du glyphe que vous avez fourni soit présent dans la police d'origine. Le sens du code fourni est qu'il sera associé à l'identifiant de glyphe correspondant dans la police résultante. Ainsi, la règle pour traiter chaque paire transmise via le paramètre dictionary parameter[code, glyph ideitifier] est que seul l'identifiant du glyphe sera pris de la police d'origine, puis il sera lié au code correspondant dans la police résultante. Cela peut être utile lorsque certains codes de la première police entrent en conflit avec les mêmes codes de la seconde police. |
| abstract [MergeFonts](../../aspose.font.common_fontmerger/fontcharactersmerger/mergefonts/#mergefonts_2)(uint[], uint[], string) | Fusionne les polices en fonction des listes de codes de caractères fournies. Pour créer la police résultante souhaitée, transmettez simplement les codes de symboles des polices d'origine que vous voulez inclure dans la police résultante. Les glyphes liés aux codes fournis seront trouvés automatiquement. Par exemple, si vous souhaitez inclure dans la police résultante les glyphes liés aux lettres A et B de la première police et les glyphes liés aux lettres C et D de la seconde police, appelez simplement cette méthode ainsi : |

### Voir aussi

* namespace [Aspose.Font.Common_FontMerger](../../aspose.font.common_fontmerger/)
* assembly [Aspose.Font](../../)


