---
title: "System::Buffers::ArrayBufferWriter::Advance método"
linktitle: "Advance"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayBufferWriter::Advance método. Notifica al escritor que se escribió una cantidad de datos en el Span/Memory de salida en C++."
type: docs
weight: 200
url: /es/cpp/system.buffers/arraybufferwriter/advance/
---
## ArrayBufferWriter::Advance method


Notifica al escritor que se escribió una cantidad de **count** datos en el Span/Memory de salida.

```cpp
void System::Buffers::ArrayBufferWriter<T>::Advance(int32_t count) override
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| conteo | int32_t | El número de elementos que fueron escritos. |
## Observaciones



Debe solicitar un nuevo búfer después de llamar a Advance para continuar escribiendo más datos y no puede escribir en un búfer adquirido previamente.

## Ver también

* Class [ArrayBufferWriter](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
