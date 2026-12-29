---
title: "System::Threading::Tasks::ResultValueTask::operator== méthode"
linktitle: "operator=="
second_title: "Aspose.Font pour C++"
description: "System::Threading::Tasks::ResultValueTask::operator== méthode. Opérateur d’égalité pour ResultValueTask en C++."
type: docs
weight: 1200
url: /fr/cpp/system.threading.tasks/resultvaluetask/operator==/
---
## ResultValueTask::operator== method


Opérateur d’égalité pour [ResultValueTask](../).

```cpp
bool System::Threading::Tasks::ResultValueTask<T>::operator==(const ResultValueTask &other) const
```


| Paramètre | Type | Description |
| --- | --- | --- |
| other | const ResultValueTask\& | L'autre [ResultValueTask](../) à comparer avec cette instance. |

### ReturnValue

bool Vrai si les deux tâches ont la même valeur de résultat ou référencent la même tâche sous‑jacent ; sinon, faux.
## Remarques



Si l’une des instances contient une valeur de résultat directe, compare les résultats directement. Sinon, compare les pointeurs de tâche sous‑jacent.
## Voir aussi

* Class [ResultValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
