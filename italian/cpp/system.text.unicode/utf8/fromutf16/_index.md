---
title: "Metodo System::Text::Unicode::Utf8::FromUtf16"
linktitle: "FromUtf16"
second_title: "Aspose.Font per C++"
description: "Metodo System::Text::Unicode::Utf8::FromUtf16. Converte uno span di caratteri UTF-16 in uno span di byte UTF-8 in C++."
type: docs
weight: 100
url: /it/cpp/system.text.unicode/utf8/fromutf16/
---
## Utf8::FromUtf16 method


Converte un intervallo di caratteri UTF-16 in un intervallo di byte UTF-8.

```cpp
static Buffers::OperationStatus System::Text::Unicode::Utf8::FromUtf16(ReadOnlySpan<char16_t> source, Span<uint8_t> destination, int32_t &charsRead, int32_t &bytesWritten, bool replaceInvalidSequences, bool isFinalBlock)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| origine | ReadOnlySpan\<char16_t\> | I caratteri sorgente UTF-16. |
| destination | Span\<uint8_t\> | Il buffer di destinazione per i byte UTF-8. |
| charsRead | int32_t\& | Il numero di caratteri sorgente consumati. |
| bytesWritten | int32_t\& | Il numero di byte di destinazione scritti. |
| replaceInvalidSequences | bool | Indica se sostituire le sequenze non valide con il carattere di sostituzione. |
| isFinalBlock | bool | Indica se questo è l'ultimo blocco di input. |

### ReturnValue

Lo stato dell'operazione.

## Vedi anche

* Enum [OperationStatus](../../../system.buffers/operationstatus/)
* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [Span](../../../system/span/)
* Class [Utf8](../)
* Namespace [System::Text::Unicode](../../)
* Library [Aspose.Font for C++](../../../)
