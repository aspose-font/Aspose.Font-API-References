---
title: "IFontMorseDecoder.Decode"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontMorseDecoder-Methode. Entschlüsselt Morsecode in Glyphen der angegebenen Schriftart"
type: docs
weight: 10
url: /de/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Entschlüsselt Morsecode in Glyphen der angegebenen Schriftart.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| morseText | String | Durch Morsecode codierter Text, z. B. Text wie "... --- ..." (SOS) |
| font | IFont | Schriftart, aus der Glyphen für den decodierten Text entnommen werden |
| alphabet | MorseAlphabets | Alphabet des Morsecodes |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im decodierten Text verwendet wird |

### Rückgabewert

Glyphen (Glyphen-Identifikatoren), die sich auf den decodierten Text beziehen

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Entschlüsselt Morsecode und zeichnet das Ergebnis im PNG-Format.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| morseText | String | Durch Morsecode codierter Text, z. B. Text wie "... --- ..." (SOS) |
| font | IFont | Schriftart, aus der Glyphen für den decodierten Text entnommen werden |
| fontSize | Double | Schriftgröße |
| lineSpacingType | LineSpacingType | Typ des Zeilenabstands. Anzahl von Pixeln oder Prozentsatz der Schriftgröße |
| lineSpacingValue | Int32 | Wert des Zeilenabstands |
| maxWidth | Int32 | Maximale Breite des Bildes in Pixeln |
| alphabet | MorseAlphabets | Alphabet des Morsecodes |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im decodierten Text verwendet wird |

### Rückgabewert

Decodierter Text im PNG-Format als Byte‑Strom

### Siehe auch

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


