---
title: "IMorseEncoder.Encode"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IMorseEncoder-Methode. Codiert Text mittels Morsecode"
type: docs
weight: 10
url: /de/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Kodiert Text mittels Morsecode.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| alphabet | MorseAlphabets | Alphabet des Morsecodes |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Codierter Text, z. B. "... --- ..." für den Eingabetext "SOS"

### Siehe auch

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Kodiert Text mittels Morsecode. Heuristische Analyse wird verwendet, um das Alphabet des Eingabetextes zu bestimmen. Das Alphabet wird anhand des ersten Wortes ausgewählt.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Codierter Text, z. B. "... --- ..." für den Eingabetext "SOS"

### Siehe auch

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


