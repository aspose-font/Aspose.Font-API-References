---
title: "System::ObjectExt::CoalesceVoid metodo"
linktitle: "CoalesceVoid"
second_title: "Aspose.Font per C++"
description: "System::ObjectExt::CoalesceVoid metodo. Implementazione dell'operatore ''??'' nel caso in cui la parte destra restituisca void (lancia, per esempio) in C++."
type: docs
weight: 800
url: /it/cpp/system/objectext/coalescevoid/
---
## ObjectExt::CoalesceVoid method


Implementazione dell'operatore '??' nel caso in cui la parte destra restituisca void (ad esempio lancia un'eccezione).

```cpp
template<typename T0,typename T1> static T0 System::ObjectExt::CoalesceVoid(T0 value, T1 func)
```


| Parametro | Descrizione |
| --- | --- |
| T0 | Tipo di valore LHS. |
| T1 | Tipo della lambda che incapsula l'espressione RHS. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| valore | T0 | Valore LHS. |
| func | T1 | Espressione RHS. |

### ReturnValue

Esegue func quando il valore è nullptr e restituisce il valore.

## Vedi anche

* Class [ObjectExt](../)
* Namespace [System](../../)
* Library [Aspose.Font for C++](../../../)
