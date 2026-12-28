---
title: "IMorseEncoder.Encode"
second_title: "Aspose.Font för .NET API-referens"
description: "IMorseEncoder-metod. Kodar text med Morse‑kod"
type: docs
weight: 10
url: /sv/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Kodar text med Morse‑kod.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| alphabet | MorseAlphabets | Alfabet för Morse-kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Kodad text, t.ex. "... --- ..." för indatatexten "SOS"

### Se även

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Kodar text med Morse‑kod. Heuristisk analys används för att beräkna alfabetet för indatat. Alfabetet väljs utifrån det första ordet.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Kodad text, t.ex. "... --- ..." för indatatexten "SOS"

### Se även

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


