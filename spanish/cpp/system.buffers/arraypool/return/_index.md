---
title: "System::Buffers::ArrayPool::Return método"
linktitle: "Retorno"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayPool::Return método. Devuelve un búfer previamente alquilado al pool en C++."
type: docs
weight: 300
url: /es/cpp/system.buffers/arraypool/return/
---
## ArrayPool::Return method


Devuelve un búfer previamente alquilado al pool.

```cpp
void System::Buffers::ArrayPool<T>::Return(const ArrayPtr<T> &array, bool clearArray=false)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| array | const ArrayPtr\<T\>\& | El búfer obtenido previamente de [Rent()](../rent/). |
| clearArray | bool | Si es true, el contenido del búfer se borra antes de almacenarlo en el pool. |
## Observaciones



Las matrices cuya longitud no coincide con la configuración de este pool (p. ej., aquellas que fueron asignadas mediante [Rent()](../rent/) más allá de m_maxArrayLength, o que provienen de otro pool) no se almacenan en el pool y simplemente se liberan mediante el recuento de referencias / el mecanismo [GC](../../../system/gc/).

## Ver también

* Typedef [ArrayPtr](../../../system/arrayptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
