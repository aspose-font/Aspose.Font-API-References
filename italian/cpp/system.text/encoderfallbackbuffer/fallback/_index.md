---
title: "System::Text::EncoderFallbackBuffer::Fallback metodo"
linktitle: "Fallback"
second_title: "Aspose.Font per C++"
description: "System::Text::EncoderFallbackBuffer::Fallback metodo. Implementa la procedura di fallback effettiva in C++."
type: docs
weight: 100
url: /it/cpp/system.text/encoderfallbackbuffer/fallback/
---
## EncoderFallbackBuffer::Fallback(char_t, int) method


Implementa la procedura di fallback reale.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknown, int index)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| charUnknown | char_t | Il codificatore di caratteri non riesce a codificare. |
| index | int | [Indice](../../../system/index/) del carattere che ha generato l'errore. |

### ReturnValue

True se il buffer elabora i caratteri sconosciuti, false se li ignora.

## Vedi anche

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## EncoderFallbackBuffer::Fallback(char_t, char_t, int) method


Implementa la procedura di fallback reale.

```cpp
virtual bool System::Text::EncoderFallbackBuffer::Fallback(char_t charUnknownHigh, char_t charUnknownLow, int index)=0
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| charUnknownHigh | char_t | Parte alta della coppia surrogata che ha generato l'errore. |
| charUnknownLow | char_t | Parte bassa della coppia surrogata che ha generato l'errore. |
| index | int | [Indice](../../../system/index/) del carattere che ha generato l'errore. |

### ReturnValue

True se il buffer elabora i caratteri sconosciuti, false se li ignora.

## Vedi anche

* Class [EncoderFallbackBuffer](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
