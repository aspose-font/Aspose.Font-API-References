---
title: "Metodo System::CastEnumeratorTo"
linktitle: "CastEnumeratorTo"
second_title: "Aspose.Font per C++"
description: "Metodo System::CastEnumeratorTo. Esegue un cast di tipo dell'enumeratore castando esplicitamente il tipo di ogni elemento su cui l'enumeratore sorgente itera in C++."
type: docs
weight: 17100
url: /it/cpp/system/castenumeratorto/
---
## System::CastEnumeratorTo method


Esegue un cast di tipo dell'enumeratore castando esplicitamente il tipo di ogni elemento su cui l'enumeratore sorgente itera.

```cpp
template<class From,class To> System::SharedPtr<System::Collections::Generic::IEnumerator<To>> System::CastEnumeratorTo(const System::SharedPtr<System::Collections::Generic::IEnumerator<From>> &enumerator)
```


| Parametro | Descrizione |
| --- | --- |
| From | Argomento di tipo dell'enumeratore da castare |
| To | Argomento di tipo dell'enumeratore risultante |

| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| enumeratore | const System::SharedPtr\<System::Collections::Generic::IEnumerator\<From\>\>\& | Enumeratore da convertire |

## Vedi anche

* Typedef [SharedPtr](../sharedptr/)
* Class [IEnumerator](../../system.collections.generic/ienumerator/)
* Namespace [System](../)
* Library [Aspose.Font for C++](../../)
