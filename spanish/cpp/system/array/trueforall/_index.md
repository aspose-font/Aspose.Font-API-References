---
title: "Método System::Array::TrueForAll"
linktitle: "TrueForAll"
second_title: "Aspose.Font para C++"
description: "Método System::Array::TrueForAll. Determina si todos los elementos en el arreglo especificado satisfacen las condiciones definidas por el predicado especificado en C++."
type: docs
weight: 6100
url: /es/cpp/system/array/trueforall/
---
## Array::TrueForAll method


Determina si todos los elementos en la matriz especificada cumplen las condiciones definidas por el predicado especificado.

```cpp
static bool System::Array<T>::TrueForAll(System::ArrayPtr<T> arr, System::Predicate<T> match)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| arr | System::ArrayPtr\<T\> | Elementos de [Array](../) con los que coincidir contra las condiciones |
| coincidir | System::Predicate\<T\> | Un predicado que define las condiciones para comparar los elementos del arreglo |

### ReturnValue

verdadero si todos los elementos del arreglo arr satisfacen las condiciones definidas por el predicado match, de lo contrario falso

## Ver también

* Typedef [ArrayPtr](../../arrayptr/)
* Typedef [Predicate](../../predicate/)
* Class [Array](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
