---
title: "Clase System::ReadOnlyMemory"
linktitle: "ReadOnlyMemory"
second_title: "Aspose.Font para C++"
description: "Clase System::ReadOnlyMemory. Representa un segmento de memoria de solo lectura respaldado por una matriz en C++."
type: docs
weight: 6000
url: /es/cpp/system/readonlymemory/
---
## ReadOnlyMemory class


Representa un segmento de memoria de solo lectura respaldado por una matriz.

```cpp
template<typename T>class ReadOnlyMemory : public System::Details::MemoryCore<T>
```

## Métodos

| Método | Descripción |
| --- | --- |
| static [get_Empty](./get_empty/)() | Obtiene una instancia vacía de [ReadOnlyMemory](./). |
| [get_Span](./get_span/)() const | Obtiene un span de solo lectura que representa la memoria actual. |
| [Slice](./slice/)(int32_t, int32_t) const | Crea una porción de la memoria de solo lectura actual. |
| static [to_ReadOnlyMemory](./to_readonlymemory/)(const ArrayPtr\<T\>\&) | Crea una instancia de [ReadOnlyMemory](./) a partir de la matriz especificada. |
| [ToString](./tostring/)() const | Convierte la memoria de solo lectura de caracteres a una representación de cadena. |
| [ToString](./tostring/)() const | Convierte la memoria de solo lectura ordinaria a una representación de cadena. |
## Observaciones


Expone un span de solo lectura sobre la región de la matriz y admite segmentación.
## Ver también

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
