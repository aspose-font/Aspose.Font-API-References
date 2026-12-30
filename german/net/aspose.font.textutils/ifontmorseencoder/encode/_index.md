---
title: "IFontMorseEncoder.Encode"
second_title: "Aspose.Font für .NET API-Referenz"
description: "IFontMorseEncoder-Methode. Codiert Text mittels Morsecode und gibt das Ergebnis als Menge von Glyphen‑Identifikatoren zurück"
type: docs
weight: 10
url: /de/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Kodiert Text mit Morsecode und gibt das Ergebnis als Menge von Glyphen (Glyphenkennungen) zurück.

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| font | IFont | Schriftart, aus der Glyphen für die Symbole Punkt und Strich entnommen werden |
| alphabet | MorseAlphabets | Alphabet des Morsecodes |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Glyphs(glyphId) bezogen auf codierten Text, z. B. "... --- ..." für den Eingabetext "SOS"

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Kodiert Text in Morsecode und gibt das Ergebnis als Menge von Glyphen (glyphId) zurück. Heuristische Analyse wird verwendet, um das Alphabet des Eingabetextes zu berechnen.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| font | IFont | Schriftart, aus der Glyphen für die Symbole Punkt und Strich entnommen werden |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Glyphs(glyphId) bezogen auf codierten Text, z. B. "... --- ..." für den Eingabetext "SOS"

### Siehe auch

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Kodiert Text mit Morsecode und zeichnet das Ergebnis im PNG-Format.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| font | IFont | Schriftart, aus der Glyphen für die Symbole Punkt und Strich entnommen werden |
| fontSize | Double | Schriftgröße |
| lineSpacingType | LineSpacingType | Typ des Zeilenabstands. Anzahl von Pixeln oder Prozentsatz der Schriftgröße |
| lineSpacingValue | Int32 | Wert des Zeilenabstands |
| maxWidth | Int32 | Maximale Breite des Bildes in Pixeln |
| alphabet | MorseAlphabets | Alphabet des Morsecodes |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Text, codiert mit Morsecode, im PNG-Format als Bytestrom

### Siehe auch

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Kodiert Text in Morsecode und zeichnet das Ergebnis im PNG-Format. Heuristische Analyse wird verwendet, um das Alphabet des Eingabetextes zu berechnen.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Text | String | Text, der mittels Morsecode codiert werden soll |
| font | IFont | Schriftart, aus der Glyphen für die Symbole Punkt und Strich entnommen werden |
| fontSize | Double | Schriftgröße |
| lineSpacingType | LineSpacingType | Typ des Zeilenabstands. Anzahl von Pixeln oder Prozentsatz der Schriftgröße |
| lineSpacingValue | Int32 | Wert des Zeilenabstands |
| maxWidth | Int32 | Maximale Breite des Bildes in Pixeln |
| inputSeparator | Char | Symbol, das zum Trennen von Wörtern im Eingabetext verwendet wird |
| outputSeparator | Char | Symbol, das zum Trennen von Wörtern im codierten Text verwendet wird |

### Rückgabewert

Text, codiert mit Morsecode, im PNG-Format als Bytestrom

### Siehe auch

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


