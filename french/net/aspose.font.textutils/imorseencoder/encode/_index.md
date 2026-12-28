---
title: "IMorseEncoder.Encode"
second_title: "Référence de l'API Aspose.Font pour .NET"
description: "Méthode IMorseEncoder. Encode le texte en code Morse"
type: docs
weight: 10
url: /fr/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Encode le texte en code Morse.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| alphabet | MorseAlphabets | Alphabet du code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Texte encodé, c’est‑à‑dire "... --- ..." pour le texte d’entrée "SOS"

### Voir aussi

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Encode le texte en code Morse. Une analyse heuristique est utilisée pour calculer l'alphabet du texte d'entrée. L'alphabet est sélectionné par le premier mot.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Paramètre | Type | Description |
| --- | --- | --- |
| texte | Chaîne | Texte à encoder en code Morse |
| inputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte d’entrée |
| outputSeparator | Caractère | Symbole utilisé pour séparer les mots dans le texte encodé |

### Valeur de retour

Texte encodé, c’est‑à‑dire "... --- ..." pour le texte d’entrée "SOS"

### Voir aussi

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


