---
title: "Método System::ObjectExt::CoalesceVoid"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font para C++"
description: "Método System::ObjectExt::CoalesceVoid. Implementación del operador ''??'' en caso de que la parte derecha devuelva void (lanza, por ejemplo) en C++."
type: docs
weight: 800
url: /es/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Implementación del operador '??' en caso de que la parte derecha devuelva void (lanza una excepción, por ejemplo).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Parámetro | Descripción |
| --- | --- |
| T0 | Tipo de valor LHS. |
| T1 | Tipo de lambda que encapsula la expresión RHS. |

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| value | T0 | Valor LHS. |
| func | T1 | Expresión RHS. |

### ReturnValue

Ejecuta func cuando el valor es nullptr y devuelve el valor.

## Ver también

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
