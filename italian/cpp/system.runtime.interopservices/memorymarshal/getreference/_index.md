---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference metodo"
linktitle: "GetReference"
second_title: "Aspose.Font per C++"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference metodo. Ottiene un riferimento al primo elemento dello span di sola lettura specificato in C++."
type: docs
weight: 400
url: /it/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


Ottiene un riferimento al primo elemento dello span di sola lettura specificato.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi nello span di sola lettura. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | Lo span di sola lettura da accedere. |

### ReturnValue

Un riferimento al primo elemento dello span di sola lettura.

## Vedi anche

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


Ottiene un riferimento al primo elemento dello span specificato.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| Parametro | Descrizione |
| --- | --- |
| T | Il tipo degli elementi nello span. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| span | const Span\<T\>\& | Lo span da accedere. |

### ReturnValue

Un riferimento al primo elemento dello span.

## Vedi anche

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
