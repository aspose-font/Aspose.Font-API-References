---
title: "IFontMorseDecoder.Decode"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontMorseDecoder-metod. Avkodar Morse‑kod till glyfer i det angivna typsnittet"
type: docs
weight: 10
url: /sv/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Avkodar Morse‑kod till glyphs i det angivna teckensnittet.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| morseText | Sträng | Text kodad med Morse-kod, t.ex. text som "... --- ..."(SOS) |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till avkodad text från |
| alphabet | MorseAlphabets | Alfabet för Morse-kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i kodad text |
| outputSeparator | Tecken | Symbol som används för att separera ord i avkodad text |

### Returvärde

Glyfer (glyphidentifierare) relaterade till avkodad text

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Avkodar Morse‑kod och ritar resultatet i PNG-format.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| morseText | Sträng | Text kodad med Morse-kod, t.ex. text som "... --- ..."(SOS) |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till avkodad text från |
| fontSize | Double | Teckenstorlek |
| lineSpacingType | LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckenhöjd |
| lineSpacingValue | Int32 | Värde för radavstånd |
| maxWidth | Int32 | Maximal bredd i pixlar för bilden |
| alphabet | MorseAlphabets | Alfabet för Morse-kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i kodad text |
| outputSeparator | Tecken | Symbol som används för att separera ord i avkodad text |

### Returvärde

Avkodad text i PNG‑format som en byte‑ström

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


