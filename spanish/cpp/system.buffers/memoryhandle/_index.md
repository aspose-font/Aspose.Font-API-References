---
title: "Clase System::Buffers::MemoryHandle"
linktitle: "MemoryHandle"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::MemoryHandle. Representa un manejador a un bloque de memoria en C++."
type: docs
weight: 500
url: /es/cpp/system.buffers/memoryhandle/
---
## MemoryHandle class


Representa un manejador a un bloque de memoria.

```cpp
class MemoryHandle : public System::IDisposable,
                     public System::Details::BoxableObjectBase
```

## Métodos

| Método | Descripción |
| --- | --- |
| [ASPOSECPP_VALUE_TYPE_IMPLEMENTS_INTERFACES](./asposecpp_value_type_implements_interfaces/)() |  |
| virtual [Dispose](./dispose/)() | Libera los recursos mantenidos por el manejador de memoria. |
| [get_Pointer](./get_pointer/)() const | Obtiene el puntero de memoria cruda asociado con este manejador. |
| [MemoryHandle](./memoryhandle/)(void *) | Inicializa una nueva instancia del tipo [MemoryHandle](./). |
## Observaciones


Este tipo de valor envuelve un puntero de memoria cruda y proporciona una abstracción de manejador desechable. Se usa para representar la propiedad de una región de memoria en APIs relacionadas con buffers. La gestión real de la memoria (asignación y liberación) no es realizada por este tipo. Todos los objetos son inmovibles en C++, por lo que simplemente mantiene un puntero al bloque de memoria.
## Ver también

* Class [IDisposable](../../system/idisposable/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
