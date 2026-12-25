---
title: "System::Threading::Tasks::ResultValueTask::operator== metodo"
linktitle: "operator=="
second_title: "Aspose.Font per C++"
description: "System::Threading::Tasks::ResultValueTask::operator== metodo. Operatore di uguaglianza per ResultValueTask in C++."
type: docs
weight: 1200
url: /it/cpp/system.threading.tasks/resultvaluetask/operator==/
---
## ResultValueTask::operator== method


Operatore di uguaglianza per [ResultValueTask](../).

```cpp
bool System::Threading::Tasks::ResultValueTask<T>::operator==(const ResultValueTask &other) const
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| other | const ResultValueTask\& | L'altro [ResultValueTask](../) da confrontare con questa istanza. |

### ReturnValue

bool True se entrambi i task hanno lo stesso valore di risultato o fanno riferimento allo stesso task sottostante; altrimenti, false.
## Osservazioni



Se una delle due istanze contiene un valore di risultato diretto, confronta i risultati direttamente. Altrimenti, confronta i puntatori al task sottostante.
## Vedi anche

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
