---
title: "IFontMorseEncoder.Encode"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontMorseEncoder. Codifica il testo in codice Morse e restituisce il risultato come insieme di glyphsglyph identifiers"
type: docs
weight: 10
url: /it/net/aspose.font.textutils/ifontmorseencoder/encode/
---
## Encode(string, IFont, MorseAlphabets, char, char) {#encode}

Codifica il testo in codice Morse e restituisce il risultato come insieme di glifi (identificatori dei glifi).

```csharp
public GlyphId[] Encode(string text, IFont font, MorseAlphabets alphabet, 
    char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| font | IFont | Font da cui prendere i glifi relativi ai simboli punto e trattino |
| alphabet | MorseAlphabets | Alfabeto del codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Glyphs(glyphId) relativi al testo codificato, ad es. "... --- ..." per il testo di input "SOS"

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, char, char) {#encode_1}

Codifica il testo in codice Morse e restituisce il risultato come insieme di glifi (glyphId). Viene utilizzata un'analisi euristica per calcolare l'alfabeto del testo di input.

```csharp
public GlyphId[] Encode(string text, IFont font, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| font | IFont | Font da cui prendere i glifi relativi ai simboli punto e trattino |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Glyphs(glyphId) relativi al testo codificato, ad es. "... --- ..." per il testo di input "SOS"

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#encode_2}

Codifica il testo in codice Morse e disegna il risultato in formato PNG.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| font | IFont | Font da cui prendere i glifi relativi ai simboli punto e trattino |
| fontSize | Double | Dimensione del font |
| lineSpacingType | LineSpacingType | Tipo di interlinea. Numero di pixel o percentuale dell'altezza del font |
| lineSpacingValue | Int32 | Valore dell'interlinea |
| maxWidth | Int32 | Larghezza massima in pixel per l'immagine |
| alphabet | MorseAlphabets | Alfabeto del codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Testo, codificato in codice Morse, in formato PNG come flusso di byte

### Vedi anche

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, IFont, double, LineSpacingType, int, int, char, char) {#encode_3}

Codifica il testo in codice Morse e disegna il risultato in formato PNG. Viene utilizzata un'analisi euristica per calcolare l'alfabeto del testo di input.

```csharp
public Stream Encode(string text, IFont font, double fontSize, LineSpacingType lineSpacingType, 
    int lineSpacingValue, int maxWidth, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| font | IFont | Font da cui prendere i glifi relativi ai simboli punto e trattino |
| fontSize | Double | Dimensione del font |
| lineSpacingType | LineSpacingType | Tipo di interlinea. Numero di pixel o percentuale dell'altezza del font |
| lineSpacingValue | Int32 | Valore dell'interlinea |
| maxWidth | Int32 | Larghezza massima in pixel per l'immagine |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Testo, codificato in codice Morse, in formato PNG come flusso di byte

### Vedi anche

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* interface [IFontMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


