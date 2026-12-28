---
title: "IFontCharactersMerger.MergeFonts"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "IFontCharactersMerger method. Fusionne les polices en fonction des listes de glyphes fournies. Recherche un code de caractère pour chaque glyphe fourni et ajoute le code de caractère trouvé avec le glyphe correspondant dans la nouvelle police résultante."
type: docs
weight: 10
url: /fr/net/aspose.font.ttfhelpers/ifontcharactersmerger/mergefonts/
---
## MergeFonts(GlyphId[], GlyphId[], string) {#mergefonts}

Fusionne les polices en fonction des listes de glyphes fournies. Recherche un code de caractère pour chaque glyphe fourni et ajoute le code de caractère trouvé avec le glyphe correspondant dans la nouvelle police résultante.

```csharp
public TtfFont MergeFonts(GlyphId[] font1Glyphs, GlyphId[] font2Glyphs, string newFontName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| font1Glyphs | GlyphId[] | Liste des glyphes de la première police |
| font2Glyphs | GlyphId[] | Liste des glyphes de la deuxième police |
| newFontName | Chaîne | Nom souhaité pour la police résultante |

### Valeur de retour

Police fusionnée

### Voir aussi

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(uint[], uint[], string) {#mergefonts_2}

Fusionne les polices en fonction des listes de codes de caractères fournies. Pour créer la police résultante souhaitée, transmettez simplement les codes de symboles des polices d'origine que vous voulez inclure dans la police résultante. Les glyphes liés aux codes fournis seront trouvés automatiquement. Par exemple, si vous souhaitez inclure dans la police résultante les glyphes liés aux lettres A et B de la première police et les glyphes liés aux lettres C et D de la seconde police, appelez simplement cette méthode ainsi :

```csharp
MergeFonts(new uint[] { 'A', 'B' }, new uint[] { 'C', 'D' }, "NewFont")
```

```csharp
public TtfFont MergeFonts(uint[] font1CharCodes, uint[] font2CharCodes, string newFontName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| font1CharCodes | UInt32[] | Codes à prendre de la première police |
| font2CharCodes | UInt32[] | Codes à prendre de la deuxième police |
| newFontName | Chaîne | Nom souhaité pour la police résultante |

### Valeur de retour

Police fusionnée

### Voir aussi

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)

---

## MergeFonts(IDictionary&lt;uint, GlyphId&gt;, IDictionary&lt;uint, GlyphId&gt;, string) {#mergefonts_1}

Cette version de méthode est conçue pour les cas où vous souhaitez définir explicitement les codes de caractères pour les glyphes dans la police résultante. Il n'est pas obligatoire que le code du glyphe que vous avez fourni soit présent dans la police d'origine. Le sens du code fourni est qu'il sera associé à l'identifiant de glyphe correspondant dans la police résultante. Ainsi, la règle pour traiter chaque paire transmise via le paramètre dictionary parameter[code, glyph ideitifier] est que seul l'identifiant du glyphe sera pris de la police d'origine, puis il sera lié au code correspondant dans la police résultante. Cela peut être utile lorsque certains codes de la première police entrent en conflit avec les mêmes codes de la seconde police.

```csharp
public TtfFont MergeFonts(IDictionary<uint, GlyphId> font1Dict, 
    IDictionary<uint, GlyphId> font2Dict, string newFontName)
```

| Paramètre | Type | Description |
| --- | --- | --- |
| font1Dict | IDictionary`2 | Dictionnaire avec des paires [code du symbole, identifiant du glyphe] de la première police |
| font2Dict | IDictionary`2 | Dictionnaire avec des paires [code du symbole, identifiant du glyphe] de la deuxième police |
| newFontName | Chaîne | Nom souhaité pour la police résultante |

### Valeur de retour

Police fusionnée

### Voir aussi

* class [TtfFont](../../../aspose.font.ttf/ttffont/)
* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFontCharactersMerger](../)
* namespace [Aspose.Font.TtfHelpers](../../../aspose.font.ttfhelpers/)
* assembly [Aspose.Font](../../../)


