---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference yöntemi"
linktitle: "GetReference"
second_title: "Aspose.Font C++ için"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference yöntemi. C++'da belirtilen salt okunur aralığın ilk öğesine bir referans alır."
type: docs
weight: 400
url: /tr/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


Belirtilen yalnızca-okunur span'ın ilk öğesine bir referans alır.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| Parametre | Açıklama |
| --- | --- |
| T | Salt okunur aralıktaki öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | Erişilecek salt okunur aralık. |

### ReturnValue

Salt okunur aralığın ilk öğesine bir referans.

## Ayrıca Bakınız

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


Belirtilen span'ın ilk öğesine bir referans alır.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| Parametre | Açıklama |
| --- | --- |
| T | Aralıktaki öğelerin türü. |

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| span | const Span\<T\>\& | Erişilecek aralık. |

### ReturnValue

Aralığın ilk öğesine bir referans.

## Ayrıca Bakınız

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
