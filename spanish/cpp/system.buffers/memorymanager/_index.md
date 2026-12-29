---
title: "Clase System::Buffers::MemoryManager"
linktitle: "MemoryManager"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::MemoryManager. Proporciona una abstracción para gestionar bloques de memoria en C++."
type: docs
weight: 600
url: /es/cpp/system.buffers/memorymanager/
---
## MemoryManager class


Proporciona una abstracción para gestionar bloques de memoria.

```cpp
template<typename T>class MemoryManager : public System::IDisposable
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos en la memoria. |
## Métodos

| Método | Descripción |
| --- | --- |
| [Dispose](./dispose/)() override | Desecha el administrador de memoria y libera cualquier recurso que posea. |
| virtual [get_Memory](./get_memory/)() | Devuelve un [Memory<T>](../../system/memory/). |
| virtual [GetSpan](./getspan/)() | Devuelve un span que envuelve la memoria subyacente. |
| virtual [Pin](./pin/)(int32_t) | Devuelve un manejador a la memoria que ha sido fijada (pinned) para que se pueda obtener su dirección. |
| virtual [Unpin](./unpin/)() | Indica que la memoria puede ser movida nuevamente; desancla la memoria previamente fijada. |

## Ver también

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
