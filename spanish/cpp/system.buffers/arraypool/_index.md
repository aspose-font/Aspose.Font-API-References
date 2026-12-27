---
title: "Clase System::Buffers::ArrayPool"
linktitle: "ArrayPool"
second_title: "Aspose.Font para C++"
description: "Clase System::Buffers::ArrayPool. Proporciona un pool seguro para subprocesos que permite reutilizar instancias de matrices gestionadas (ArrayPtr<T>) en C++."
type: docs
weight: 200
url: /es/cpp/system.buffers/arraypool/
---
## ArrayPool class


Proporciona un pool seguro para subprocesos para reutilizar instancias de matrices gestionadas ([ArrayPtr<T>](../../system/arrayptr/)).

```cpp
template<typename T>class ArrayPool : public System::Object
```


| Parámetro | Descripción |
| --- | --- |
| T | El tipo de elementos que contienen las matrices del pool. |
## Métodos

| Método | Descripción |
| --- | --- |
| explicit [ArrayPool](./arraypool/)(int32_t, int32_t) | Crea una instancia de [ArrayPool](./). |
| static [Create](./create/)(int32_t, int32_t) | Crea una nueva instancia de pool con opciones de configuración personalizadas. |
| static [get_Shared](./get_shared/)() | Obtiene la instancia del pool compartido a nivel de proceso. La instancia se crea de forma perezosa en el primer acceso y se configura con las opciones predeterminadas. |
| [Rent](./rent/)(int32_t) | Obtiene un búfer que tenga al menos **minimumLength** de longitud. |
| [Return](./return/)(const ArrayPtr\<T\>\&, bool) | Devuelve un búfer previamente alquilado al pool. |

## Ver también

* Class [Object](../../system/object/)
* Namespace [System::Buffers](../)
* Library [Aspose.Font for C++](../../)
