---
title: "System::Runtime::InteropServices::MemoryMarshal clase"
linktitle: "MemoryMarshal"
second_title: "Aspose.Font para C++"
description: "System::Runtime::InteropServices::MemoryMarshal clase. Proporciona una implementación de marshaling de memoria. Solo para compatibilidad con código traducido, ya que no se admite código administrado en el lado C++. Este es un tipo estático sin servicios de instancia. Nunca debe crear instancias de él por ningún medio en C++."
type: docs
weight: 200
url: /es/cpp/system.runtime.interopservices/memorymarshal/
---
## MemoryMarshal class


Proporciona una implementación de marshaling de memoria. Solo para compatibilidad con el código traducido, ya que no se admite código administrado en el lado C++. Este es un tipo estático sin servicios de instancia. Nunca debe crear instancias de él por ningún medio.

```cpp
class MemoryMarshal
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [AsBytes](./asbytes/)(const Span\<T\>\&) | Convierte un [Span](../../system/span/) de un tipo primitivo T a un [Span](../../system/span/) de bytes. |
| static [AsMemory](./asmemory/)(const ReadOnlyMemory\<T\>\&) | Convierte un [ReadOnlyMemory](../../system/readonlymemory/) a un [Memory](../../system/memory/) mutable. |
| static [Cast](./cast/)(const Span\<TFrom\>\&) | Convierte un [Span](../../system/span/) de un tipo primitivo TFrom a otro tipo primitivo TTo. |
| static [GetReference](./getreference/)(const Span\<T\>\&) | Obtiene una referencia al primer elemento del span especificado. |
| static [GetReference](./getreference/)(const ReadOnlySpan\<T\>\&) | Obtiene una referencia al primer elemento del span de solo lectura especificado. |
## Ver también

* Namespace [System::Runtime::InteropServices](../)
* Library [Aspose.Font for C++](../../)
