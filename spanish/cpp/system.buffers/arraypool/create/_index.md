---
title: "System::Buffers::ArrayPool::Create método"
linktitle: "Create"
second_title: "Aspose.Font para C++"
description: "System::Buffers::ArrayPool::Create método. Crea una nueva instancia de pool con opciones de configuración personalizadas en C++."
type: docs
weight: 400
url: /es/cpp/system.buffers/arraypool/create/
---
## ArrayPool::Create method


Crea una nueva instancia de pool con opciones de configuración personalizadas.

```cpp
static SharedPtr<ArrayPool<T>> System::Buffers::ArrayPool<T>::Create(int32_t maxArrayLength, int32_t maxArraysPerBucket)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| maxArrayLength | int32_t | La longitud máxima de la matriz que puede ser almacenada en el pool. |
| maxArraysPerBucket | int32_t | El número máximo de matrices almacenadas en cada cubeta. |

### ReturnValue

Un [ArrayPool](../) con la configuración especificada.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [ArrayPool](../)
* Namespace [System::Buffers](../../)
* Library [Aspose.Font for C++](../../../)
