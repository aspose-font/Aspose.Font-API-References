---
title: "System::Runtime::InteropServices::MemoryMarshal::GetReference método"
linktitle: "GetReference"
second_title: "Aspose.Font para C++"
description: "System::Runtime::InteropServices::MemoryMarshal::GetReference método. Obtiene una referencia al primer elemento del span de solo lectura especificado en C++."
type: docs
weight: 400
url: /es/cpp/system.runtime.interopservices/memorymarshal/getreference/
---
## MemoryMarshal::GetReference(const ReadOnlySpan\<T\>\&) method


Obtiene una referencia al primer elemento del span de solo lectura especificado.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const ReadOnlySpan<T> &span)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los elementos en el span de solo lectura. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const ReadOnlySpan\<T\>\& | El span de solo lectura a acceder. |

### ReturnValue

Una referencia al primer elemento del span de solo lectura.

## Ver también

* Class [ReadOnlySpan](../../../system/readonlyspan/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
## MemoryMarshal::GetReference(const Span\<T\>\&) method


Obtiene una referencia al primer elemento del span especificado.

```cpp
template<typename T> static T & System::Runtime::InteropServices::MemoryMarshal::GetReference(const Span<T> &span)
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los elementos en el span. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| span | const Span\<T\>\& | El span a acceder. |

### ReturnValue

Una referencia al primer elemento del span.

## Ver también

* Class [Span](../../../system/span/)
* Class [MemoryMarshal](../)
* Namespace [System::Runtime::InteropServices](../../)
* Library [Aspose.Font for C++](../../../)
