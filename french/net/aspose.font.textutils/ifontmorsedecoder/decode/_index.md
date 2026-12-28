---
title: "IFontMorseDecoder.Decode"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IFontMorseDecoder. Déchiffre le code Morse en glyphes de la police spécifiée"
type: docs
weight: 10
url: /fr/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Déchiffre le code Morse en glyphes de la police spécifiée.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| morseText | Chaîne | Texte encodé en code Morse, c’est‑à‑dire texte comme "... --- ..."(SOS) |
| font | IFont | Police à partir de laquelle prendre les glyphes liés au texte décodé |
| alphabet | MorseAlphabets | Alphabet du code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte décodé |

### Valeur de retour

Glyphes (identifiants de glyphes) liés au texte décodé

### Voir aussi

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Déchiffre le code Morse et dessine le résultat au format PNG.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| morseText | Chaîne | Texte encodé en code Morse, c’est‑à‑dire texte comme "... --- ..."(SOS) |
| font | IFont | Police à partir de laquelle prendre les glyphes liés au texte décodé |
| fontSize | Double | Taille de police |
| lineSpacingType | LineSpacingType | Type d'espacement de ligne. Nombre de pixels ou pourcentage de la hauteur de la police |
| lineSpacingValue | Int32 | Valeur de l'espacement de ligne |
| maxWidth | Int32 | Largeur maximale en pixels pour l'image |
| alphabet | MorseAlphabets | Alphabet du code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte décodé |

### Valeur de retour

Texte décodé au format PNG sous forme de flux d’octets

### Voir aussi

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


