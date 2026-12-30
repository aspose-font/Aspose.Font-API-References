---
title: "System::Runtime::InteropServices::MemoryMarshal::AsBytes-Methode"
linktitle: "AsBytes"
second_title: "Aspose.Font für C++"
description: "System::Runtime::InteropServices::MemoryMarshal::AsBytes-Methode. Castet einen Span eines primitiven Typs T zu einem Span von Bytes in C++."
type: docs
weight: 100
url: /de/cpp/system.runtime.interopservices/memorymarshal/asbytes/
---
## MemoryMarshal::AsBytes method


Castet einen [Span](../../../system/span/) eines primitiven Typs T zu einem [Span](../../../system/span/) von Bytes.

```cpp
template<typename T> static Span<uint8_t> System::Runtime::InteropServices::MemoryMarshal::AsBytes(const Span<T> &span)
```


| Parameter | Beschreibung |
| --- | --- |
| T | Der Typ der Elemente im Span. |

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| span | const Span\<T\>\& | Der zu castende Span. |

### ReturnValue

Ein Span von Bytes, der denselben Speicher wie der ursprüngliche Span darstellt.

## Siehe auch

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
