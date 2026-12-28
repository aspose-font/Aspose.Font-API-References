---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference metod"
linktitle: "GetReference"
second_title: "Aspose.Font för C++"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference metod. Hämtar en referens till det första elementet i det angivna skrivskyddade spannet i C++."
type: docs
weight: 400
url: /sv/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


Hämtar en referens till det första elementet i den angivna skrivskyddade spannen.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i det skrivskyddade spannet. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | Det skrivskyddade spannet att komma åt. |

### ReturnValue

En referens till det första elementet i det skrivskyddade spannet.

## Se även

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


Hämtar en referens till det första elementet i den angivna spannen.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| Parameter | Beskrivning |
| --- | --- |
| T | Typen av element i span. |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| span | const Span\<T\>\& | Span att komma åt. |

### ReturnValue

En referens till det första elementet i span.

## Se även

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
