---
title: "System::Threading::Tasks::ResultTask::ContinueWith metod"
linktitle: "ContinueWith"
second_title: "Aspose.Font för C++"
description: "System::Threading::Tasks::ResultTask::ContinueWith metod. Skapar en fortsättning som körs när resultatuppgiften slutförs i C++."
type: docs
weight: 400
url: /sv/cpp/system.threading.tasks/resulttask/continuewith/
---
## ResultTask::ContinueWith(const Action\<RTaskPtr\<T\>\>\&) method


Skapar en fortsättning som körs när resultatuppgiften är slutförd.

```cpp
TaskPtr System::Threading::Tasks::ResultTask<T>::ContinueWith(const Action<RTaskPtr<T>> &continuationAction)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| continuationAction | const Action\<RTaskPtr\<T\>\>\& | [Action](../../../system/action/) att köras när denna uppgift slutförs, och tar emot denna resultatuppgift |

### ReturnValue

[TaskPtr](../../../system/taskptr/) A new task representing the continuation
## Anmärkningar



Fortsättningsåtgärden får denna [ResultTask](../) för att komma åt resultatvärdet

## Se även

* Typedef [TaskPtr](../../../system/taskptr/)
* Typedef [Action](../../../system/action/)
* Typedef [RTaskPtr](../../../system/rtaskptr/)
* Class [ResultTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ResultTask::ContinueWith(const Action\<TaskPtr\>\&) method


Skapar en fortsättning som körs när uppgiften är slutförd.

```cpp
TaskPtr System::Threading::Tasks::Task::ContinueWith(const Action<TaskPtr> &continuationAction)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| continuationAction | const Action\<TaskPtr\>\& | [Action](../../../system/action/) att köras när denna uppgift slutförs |

### ReturnValue

[TaskPtr](../../../system/taskptr/) A new task representing the continuation

## Se även

* Typedef [TaskPtr](../../../system/taskptr/)
* Typedef [Action](../../../system/action/)
* Class [ResultTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ResultTask::ContinueWith(const Func\<RTaskPtr\<T\>, TNewResult\>\&) method


Skapar en fortsättning som körs när resultatuppgiften är slutförd.

```cpp
template<typename TNewResult> RTaskPtr<TNewResult> System::Threading::Tasks::ResultTask<T>::ContinueWith(const Func<RTaskPtr<T>, TNewResult> &continuationFunction)
```


| Parameter | Beskrivning |
| --- | --- |
| TNewResult | Resultattyp för uppgiftsfortsättning |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| continuationFunction | const Func\<RTaskPtr\<T\>, TNewResult\>\& | Funktion för att hämta fortsättningsresultatet när denna uppgift slutförs, och tar emot denna resultatuppgift |

### ReturnValue

[RTaskPtr](../../../system/rtaskptr/) A new task representing the continuation
## Anmärkningar



Fortsättningsfunktionen får denna [ResultTask](../) för att komma åt resultatvärdet

## Se även

* Typedef [RTaskPtr](../../../system/rtaskptr/)
* Class [Func](../../../system/func/)
* Class [ResultTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ResultTask::ContinueWith(const Func\<TaskPtr, TResult\>\&) method


Skapar en fortsättning som körs när uppgiften är slutförd.

```cpp
template<typename TResult> RTaskPtr<TResult> System::Threading::Tasks::Task::ContinueWith(const Func<TaskPtr, TResult> &continuationFunction)
```


| Parameter | Beskrivning |
| --- | --- |
| TResult | En typ av uppgiftsresultat |

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| continuationFunction | const Func\<TaskPtr, TResult\>\& | Funktion för att hämta resultatet när denna uppgift slutförs |

### ReturnValue

[RTaskPtr](../../../system/rtaskptr/) A new task representing the continuation

## Se även

* Typedef [RTaskPtr](../../../system/rtaskptr/)
* Class [Func](../../../system/func/)
* Typedef [TaskPtr](../../../system/taskptr/)
* Class [ResultTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
