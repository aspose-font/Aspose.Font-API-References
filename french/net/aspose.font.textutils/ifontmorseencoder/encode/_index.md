---
title: "IFontMorseEncoder.Encode"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontMorseEncoder. Encode le texte en code Morse et renvoie le résultat sous forme d’ensemble de glyphsglyph identifiers"
type: docs
weight: 10
url: /fr/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Encode le texte en code Morse et renvoie le résultat sous forme d'ensemble de glyphes (identifiants de glyphes).

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| font | IFont | Police à partir de laquelle prendre les glyphes liés aux symboles point et tiret |
| alphabet | MorseAlphabets | Alphabet du code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Glyphes(glyphId) liés au texte encodé, c.-à-d. "... --- ..." pour le texte d'entrée "SOS"

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Encode le texte en code Morse et renvoie le résultat sous forme d'ensemble de glyphes(glyphId). Une analyse heuristique est utilisée pour calculer l'alphabet du texte d'entrée.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| font | IFont | Police à partir de laquelle prendre les glyphes liés aux symboles point et tiret |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Glyphes(glyphId) liés au texte encodé, c.-à-d. "... --- ..." pour le texte d'entrée "SOS"

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Encode le texte en code Morse et dessine le résultat au format PNG.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| font | IFont | Police à partir de laquelle prendre les glyphes liés aux symboles point et tiret |
| fontSize | Double | Taille de police |
| lineSpacingType | LineSpacingType | Type d'espacement de ligne. Nombre de pixels ou pourcentage de la hauteur de la police |
| lineSpacingValue | Int32 | Valeur de l'espacement de ligne |
| maxWidth | Int32 | Largeur maximale en pixels pour l'image |
| alphabet | MorseAlphabets | Alphabet du code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Texte, encodé en code Morse, au format PNG sous forme de flux d'octets

### Voir aussi

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Encode le texte en code Morse et dessine le résultat au format PNG. Une analyse heuristique est utilisée pour calculer l'alphabet du texte d'entrée.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| font | IFont | Police à partir de laquelle prendre les glyphes liés aux symboles point et tiret |
| fontSize | Double | Taille de police |
| lineSpacingType | LineSpacingType | Type d'espacement de ligne. Nombre de pixels ou pourcentage de la hauteur de la police |
| lineSpacingValue | Int32 | Valeur de l'espacement de ligne |
| maxWidth | Int32 | Largeur maximale en pixels pour l'image |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Texte, encodé en code Morse, au format PNG sous forme de flux d'octets

### Voir aussi

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


