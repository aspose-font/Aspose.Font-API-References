---
title: "System::Text::Decoder::GetCharCount metodo"
linktitle: "GetCharCount"
second_title: "Aspose.Font per C++"
description: "System::Text::Decoder::GetCharCount metodo. Restituisce il numero di caratteri necessari per decodificare un buffer in C++."
type: docs
weight: 400
url: /it/cpp/system.text/decoder/getcharcount/
---
## Decoder::GetCharCount(ArrayPtr\<uint8_t\>, int, int) method


Ottiene il numero di caratteri necessari per decodificare un buffer.

```cpp
virtual int System::Text::Decoder::GetCharCount(ArrayPtr<uint8_t> bytes, int index, int count)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| byte | ArrayPtr\<uint8_t\> | Byte da decodificare. |
| index | int | [Buffer](../../../system/buffer/) offset. |
| count | int | Numero di byte da decodificare. |

### ReturnValue

Numero di caratteri richiesti per decodificare il buffer.

## Vedi anche

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## Decoder::GetCharCount(ArrayPtr\<uint8_t\>, int, int, bool) method


Ottiene il numero di caratteri necessari per decodificare un buffer.

```cpp
virtual int System::Text::Decoder::GetCharCount(ArrayPtr<uint8_t> bytes, int index, int count, bool flush)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| byte | ArrayPtr\<uint8_t\> | Byte da decodificare. |
| index | int | [Buffer](../../../system/buffer/) offset. |
| count | int | Numero di byte da decodificare. |
| flush | bool | Se true, pulisce lo stato interno del decodificatore dopo il calcolo. |

### ReturnValue

Numero di caratteri richiesti per decodificare il buffer.

## Vedi anche

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## Decoder::GetCharCount(const uint8_t *, int, bool) method


Ottiene il numero di caratteri necessari per decodificare un buffer.

```cpp
virtual int System::Text::Decoder::GetCharCount(const uint8_t *bytes, int count, bool flush)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| byte | const uint8_t * | Byte da decodificare. |
| count | int | Numero di byte da decodificare. |
| flush | bool | Se true, pulisce lo stato interno del decodificatore dopo il calcolo. |

### ReturnValue

Numero di caratteri richiesti per decodificare il buffer.

## Vedi anche

* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
