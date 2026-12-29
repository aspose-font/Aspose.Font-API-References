---
title: "IMorseEncoder.Encode"
second_title: "Riferimento API di Aspose.Font per .NET"
description: "Metodo IMorseEncoder. Codifica il testo in codice Morse"
type: docs
weight: 10
url: /it/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Codifica il testo in codice Morse.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| alphabet | MorseAlphabets | Alfabeto del codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Testo codificato, cioè "... --- ..." per il testo di input "SOS"

### Vedi anche

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Codifica il testo in codice Morse. Viene utilizzata un'analisi euristica per calcolare l'alfabeto del testo di input. L'alfabeto è selezionato dalla prima parola.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| testo | Stringa | Testo da codificare in codice Morse |
| inputSeparator | Char | Simbolo usato per separare le parole nel testo di input |
| outputSeparator | Char | Simbolo usato per separare le parole nel testo codificato |

### Valore di ritorno

Testo codificato, cioè "... --- ..." per il testo di input "SOS"

### Vedi anche

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


