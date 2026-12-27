---
title: "System::Buffers::ArrayBufferWriter clase"
linktitle: "ArrayBufferWriter"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayBufferWriter clase. Representa un sumidero de salida basado en heap y respaldado por un arreglo, en el que se pueden escribir datos en C++."
type: docs
weight: 100
url: /es/cpp/system.buffers/arraybufferwriter/
---
## ArrayBufferWriter class


Representa un sumidero de salida basado en heap y respaldado por un arreglo, en el que se pueden escribir datos.

```cpp
template<typename T>class ArrayBufferWriter : public System::Buffers::IBufferWriter<T>
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de los elementos que contiene el escritor. |
## Métodos

| Método | Descripción |
| --- | --- |
| [Advance](./advance/)(int32_t) override | Notifica al escritor que se escribió una cantidad de **count** datos en el Span/Memory de salida. |
| [ArrayBufferWriter](./arraybufferwriter/)() | Crea una instancia de un [ArrayBufferWriter](./), en la que se pueden escribir datos, con la capacidad inicial predeterminada. |
| explicit [ArrayBufferWriter](./arraybufferwriter/)(int32_t) | Crea una instancia de un [ArrayBufferWriter](./), en la que se pueden escribir datos, con una capacidad inicial especificada. |
| [Clear](./clear/)() | Borra los datos escritos en el búfer subyacente. |
| [get_Capacity](./get_capacity/)() const | Devuelve la cantidad total de espacio dentro del búfer subyacente. |
| [get_FreeCapacity](./get_freecapacity/)() const | Devuelve la cantidad de espacio disponible que aún se puede escribir sin forzar al búfer subyacente a crecer. |
| [get_WrittenCount](./get_writtencount/)() const | Devuelve la cantidad de datos escritos en el búfer subyacente hasta ahora. |
| [get_WrittenMemory](./get_writtenmemory/)() const | Devuelve los datos escritos en el búfer subyacente hasta ahora, como un [ReadOnlyMemory](../../system/readonlymemory/). |
| [get_WrittenSpan](./get_writtenspan/)() const | Devuelve los datos escritos en el búfer subyacente hasta ahora, como un [ReadOnlySpan](../../system/readonlyspan/). |
| [GetMemory](./getmemory/)(int32_t) override | Devuelve un [Memory](../../system/memory/) para escribir que tiene al menos la longitud solicitada (especificada por **sizeHint**). Si no se proporciona **sizeHint** (o es igual a 0), se devuelve algún búfer no vacío. |
| [GetSpan](./getspan/)(int32_t) override | Devuelve un [Span](../../system/span/) para escribir que tiene al menos la longitud solicitada (especificada por **sizeHint**). Si no se proporciona **sizeHint** (o es igual a 0), se devuelve algún búfer no vacío. |
| [ResetWrittenCount](./resetwrittencount/)() | Restablece los datos escritos en el búfer subyacente sin poner a cero su contenido. |

## Ver también

* Class [IBufferWriter](../ibufferwriter/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
