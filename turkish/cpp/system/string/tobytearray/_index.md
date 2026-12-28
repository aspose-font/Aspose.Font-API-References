---
title: "System::String::ToByteArray yöntemi"
linktitle: "ToByteArray"
second_title: "Aspose.Font C++ için"
description: "System::String::ToByteArray yöntemi. Dizeyi veya dize altparçasını C++ içinde bayt dizisine dönüştürür."
type: docs
weight: 4800
url: /tr/cpp/system/string/tobytearray/
---
## String::ToByteArray method


Stringi veya alt diziyi bayt dizisine dönüştürür.

```cpp
ArrayPtr<uint8_t> System::String::ToByteArray(int32_t startIndex=0, int32_t length=INT32_MAX, bool LE=true) const
```


| Parametre | Tür | Açıklama |
| --- | --- | --- |
| startIndex | int32_t | Alt dize başlangıç indeksi. |
| uzunluk | int32_t | Alt dize uzunluğu. |
| LE | bool | Doğruysa, karakterleri küçük endian kullanarak kodlayın; aksi takdirde büyük endian kullanın. |

### ReturnValue

[Array](../../array/) containing bytes representing characters of the string.

## Ayrıca Bakınız

* Typedef [ArrayPtr](../../arrayptr/)
* Class [String](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
