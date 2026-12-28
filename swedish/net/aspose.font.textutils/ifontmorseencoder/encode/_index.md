---
title: "IFontMorseEncoder.Encode"
second_title: "Aspose.Font för .NET API-referens"
description: "IFontMorseEncoder-metod. Kodar text med Morse‑kod och returnerar resultatet som en uppsättning av glyfer (glyphidentifierare)"
type: docs
weight: 10
url: /sv/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Kodar text med Morse-kod och returnerar resultatet som en uppsättning av glyfer (glyph identifierare).

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till symbolerna punkt och streck från |
| alphabet | MorseAlphabets | Alfabet för Morse-kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Glyfer(glyphId) relaterade till kodad text, t.ex. "... --- ..." för indatatexten "SOS"

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Kodar text i Morse-kod och returnerar resultatet som en uppsättning av glyfer (glyphId). Heuristisk analys används för att beräkna alfabetet för den inmatade texten.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till symbolerna punkt och streck från |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Glyfer(glyphId) relaterade till kodad text, t.ex. "... --- ..." för indatatexten "SOS"

### Se även

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Kodar text med Morse-kod och ritar resultatet i PNG-format.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till symbolerna punkt och streck från |
| fontSize | Double | Teckenstorlek |
| lineSpacingType | LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckenhöjd |
| lineSpacingValue | Int32 | Värde för radavstånd |
| maxWidth | Int32 | Maximal bredd i pixlar för bilden |
| alphabet | MorseAlphabets | Alfabet för Morse-kod |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Text, kodad med Morse‑kod, i PNG‑format som en byte‑ström

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Kodar text i Morse-kod och ritar resultatet i PNG-format. Heuristisk analys används för att beräkna alfabetet för den inmatade texten.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| text | Sträng | Text att koda med Morse‑kod |
| teckensnitt | IFont | Typsnitt att hämta glyfer relaterade till symbolerna punkt och streck från |
| fontSize | Double | Teckenstorlek |
| lineSpacingType | LineSpacingType | Typ av radavstånd. Antal pixlar eller procent av teckenhöjd |
| lineSpacingValue | Int32 | Värde för radavstånd |
| maxWidth | Int32 | Maximal bredd i pixlar för bilden |
| inputSeparator | Tecken | Symbol som används för att separera ord i indatatext |
| outputSeparator | Tecken | Symbol som används för att separera ord i kodad text |

### Returvärde

Text, kodad med Morse‑kod, i PNG‑format som en byte‑ström

### Se även

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


