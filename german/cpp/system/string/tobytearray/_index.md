---
title: "System::String::ToByteArray-Methode"
linktitle: "ToByteArray"
second_title: "Aspose.Font für C++"
description: "System::String::ToByteArray-Methode. Konvertiert Zeichenfolge oder Teilzeichenfolge in ein Byte-Array in C++."
type: docs
weight: 4800
url: /de/cpp/system/string/tobytearray/
---
## String::ToByteArray method


Konvertiert einen String oder Teilstring in ein Byte‑Array.

```cpp
ArrayPtr<uint8_t> System::String::ToByteArray(int32_t startIndex=0, int32_t length=INT32_MAX, bool LE=true) const
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| startIndex | int32_t | Startindex des Teilstrings. |
| Länge | int32_t | Länge des Teilstrings. |
| LE | bool | Falls true, Zeichen mit Little-Endianness kodieren; andernfalls Big-Endianness verwenden. |

### ReturnValue

[Array](../../array/) containing bytes representing characters of the string.

## Siehe auch

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
