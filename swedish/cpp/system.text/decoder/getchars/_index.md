---
title: "System::Text::Decoder::GetChars metod"
linktitle: "GetChars"
second_title: "Aspose.Font för C++"
description: "System::Text::Decoder::GetChars metod. Hämta tecknen som resultat av att avkoda en buffert i C++."
type: docs
weight: 500
url: /sv/cpp/system.text/decoder/getchars/
---
## Decoder::GetChars(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int) method


Hämtar tecknen som resultat av att avkoda en buffert.

```cpp
virtual int System::Text::Decoder::GetChars(ArrayPtr<uint8_t> bytes, int byteIndex, int byteCount, ArrayPtr<char_t> chars, int charIndex)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| byte | ArrayPtr\<uint8_t\> | Byte att avkoda. |
| byteIndex | int | Inmatningsbuffertens offset. |
| byteCount | int | Storlek på inmatningsbuffert. |
| tecken | ArrayPtr\<char_t\> | Målbuffert för tecken. |
| charIndex | int | Förskjutning i målarray. |

### ReturnValue

Antal tecken skrivna.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## Decoder::GetChars(ArrayPtr\<uint8_t\>, int, int, ArrayPtr\<char_t\>, int, bool) method


Hämtar tecknen som resultat av att avkoda en buffert.

```cpp
virtual int System::Text::Decoder::GetChars(ArrayPtr<uint8_t> bytes, int byteIndex, int byteCount, ArrayPtr<char_t> chars, int charIndex, bool flush)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| byte | ArrayPtr\<uint8_t\> | Byte att avkoda. |
| byteIndex | int | Inmatningsbuffertens offset. |
| byteCount | int | Storlek på inmatningsbuffert. |
| tecken | ArrayPtr\<char_t\> | Målbuffert för tecken. |
| charIndex | int | Förskjutning i målarray. |
| flush | bool | Om sant, rensar det interna avkodartillståndet efter beräkning. |

### ReturnValue

Antal tecken skrivna.

## Se även

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
## Decoder::GetChars(const uint8_t *, int, char_t *, int, bool) method


Hämtar tecknen som resultat av att avkoda en buffert.

```cpp
virtual int System::Text::Decoder::GetChars(const uint8_t *bytes, int byteCount, char_t *chars, int charCount, bool flush)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| byte | const uint8_t * | Byte att avkoda. |
| byteCount | int | Storlek på inmatningsbuffert. |
| tecken | char_t * | Målbuffert för tecken. |
| charCount | int | Storlek på målarray. |
| flush | bool | Om sant, rensar det interna avkodartillståndet efter beräkning. |

### ReturnValue

Antal tecken skrivna.

## Se även

* Class [Decoder](../)
* Namespace [System::Text](../../)
* Library [Aspose.Font for C++](../../../)
