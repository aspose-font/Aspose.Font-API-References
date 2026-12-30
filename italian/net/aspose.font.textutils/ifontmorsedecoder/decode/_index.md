---
title: "IFontMorseDecoder.Decode"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IFontMorseDecoder. Decifra il codice Morse in glifi del font specificato"
type: docs
weight: 10
url: /it/net/aspose.font.textutils/ifontmorsedecoder/decode/
---
## Decode(string, IFont, MorseAlphabets, char, char) {#decode}

Decifra il codice Morse in glifi del font specificato.

```csharp
public GlyphId[] Decode(string morseText, IFont font, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| morseText | Stringa | Testo codificato in codice Morse, cioè testo come "... --- ..." (SOS) |
| font | IFont | Font da cui prendere i glifi relativi al testo decodificato |
| alphabet | MorseAlphabets | Alfabeto del codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo decodificato |

### Valore di ritorno

Glifi (identificatori di glifo) relativi al testo decodificato

### Vedi anche

* class [GlyphId](../../../aspose.font.glyphs/glyphid/)
* interface [IFont](../../../aspose.font/ifont/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Decode(string, IFont, double, LineSpacingType, int, int, MorseAlphabets, char, char) {#decode_1}

Decifra il codice Morse e disegna il risultato in formato PNG.

```csharp
public Stream Decode(string morseText, IFont font, double fontSize, 
    LineSpacingType lineSpacingType, int lineSpacingValue, int maxWidth, 
    MorseAlphabets alphabet = MorseAlphabets.Latin, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| morseText | Stringa | Testo codificato in codice Morse, cioè testo come "... --- ..." (SOS) |
| font | IFont | Font da cui prendere i glifi relativi al testo decodificato |
| fontSize | Double | Dimensione del font |
| lineSpacingType | LineSpacingType | Tipo di interlinea. Numero di pixel o percentuale dell'altezza del font |
| lineSpacingValue | Int32 | Valore dell'interlinea |
| maxWidth | Int32 | Larghezza massima in pixel per l'immagine |
| alphabet | MorseAlphabets | Alfabeto del codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo decodificato |

### Valore di ritorno

Testo decodificato in formato PNG come flusso di byte

### Vedi anche

* interface [IFont](../../../aspose.font/ifont/)
* enum [LineSpacingType](../../../aspose.font.renderers/renderingutils.linespacingtype/)
* enum [MorseAlphabets](../../morsealphabets/)
* interface [IFontMorseDecoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


