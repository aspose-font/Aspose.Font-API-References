---
title: "IMorseEncoder.Encode"
second_title: "Referencia de API de Aspose.Font para .NET"
description: "Método IMorseEncoder. Codifica texto en código Morse"
type: docs
weight: 10
url: /es/net/aspose.font.textutils/imorseencoder/encode/
---
## Encode(string, MorseAlphabets, char, char) {#encode}

Codifica texto en código Morse.

```csharp
public string Encode(string text, MorseAlphabets alphabet, char inputSeparator = ' ', 
    char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| alfabeto | MorseAlphabets | Alfabeto del código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Texto codificado, por ejemplo "... --- ..." para el texto de entrada "SOS"

### Ver también

* enum [MorseAlphabets](../../morsealphabets/)
* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)

---

## Encode(string, char, char) {#encode_1}

Codifica texto en código Morse. Se utiliza análisis heurístico para calcular el alfabeto del texto de entrada. El alfabeto se selecciona por la primera palabra.

```csharp
public string Encode(string text, char inputSeparator = ' ', char outputSeparator = '/')
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| texto | String | Texto a codificar en código Morse |
| inputSeparator | Carácter | Símbolo usado para separar palabras en el texto de entrada |
| outputSeparator | Carácter | Símbolo usado para separar palabras en el texto codificado |

### Valor devuelto

Texto codificado, por ejemplo "... --- ..." para el texto de entrada "SOS"

### Ver también

* interface [IMorseEncoder](../)
* namespace [Aspose.Font.TextUtils](../../../aspose.font.textutils/)
* assembly [Aspose.Font](../../../)


