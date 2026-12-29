---
title: "Clase System::Memory"
linktitle: "Memory"
second_title: "Aspose.Font para C++"
description: "Clase System::Memory. Representa un segmento de memoria mutable respaldado por una matriz en C++."
type: docs
weight: 5000
url: /es/cpp/system/memory/
---
## Memory class


Representa un segmento de memoria mutable respaldado por una matriz.

```cpp
template<typename T>class Memory : public System::Details::MemoryCore<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| [CopyTo](./copyto/)(const Memory\&) | Copia el contenido de esta memoria a la memoria de destino. |
| static [get_Empty](./get_empty/)() | Obtiene una instancia vacía de [Memory](./). |
| [get_Span](./get_span/)() const | Obtiene un span que representa la memoria actual. |
| [operator ReadOnlyMemory< T >](./operatorreadonlymemory_t_/)() const | Convierte implícitamente [Memory](./) a [ReadOnlyMemory](../readonlymemory/). |
| [Slice](./slice/)(int32_t, int32_t) const | Crea una porción de la memoria actual. |
| static [to_Memory](./to_memory/)(const ArrayPtr\<T\>\&) | Crea una instancia de [Memory](./) a partir de la matriz especificada. |
| [ToString](./tostring/)() const | Convierte la memoria de caracteres a una representación de cadena. |
| [ToString](./tostring/)() const | Convierte la memoria ordinaria a una representación de cadena. |
| [TryCopyTo](./trycopyto/)(const Memory\&) | Intenta copiar el contenido de esta memoria a la memoria de destino. |
## Observaciones


Expone un span sobre la región de la matriz y admite segmentación y copia.
## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
