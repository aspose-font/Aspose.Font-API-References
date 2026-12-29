---
title: "metodo System::CovariantCast"
linktitle: "CovariantCast"
second_title: "Aspose.Font per C++"
description: "Metodo System::CovariantCast. Esegue un cast covariante da un oggetto a un'interfaccia covariante che implementa in C++."
type: docs
weight: 17700
url: /it/cpp/system/covariantcast/
---
## System::CovariantCast method


Esegue un cast covariante da un oggetto a un'interfaccia covariante che implementa.

```cpp
template<class From,class To> auto System::CovariantCast(const From &from)
```


| Parametro | Descrizione |
| --- | --- |
| From | Tipo dell'interfaccia da cui eseguire il cast. |
| To | Tipo dell'interfaccia verso cui eseguire il cast. |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| from | const From\& | [Object](../object/) che implementa l'interfaccia di tipo From da cui eseguire il cast. |

### ReturnValue

Adapter proxy che implementa l'interfaccia To e memorizza l'oggetto from al suo interno

## Vedi anche

* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
