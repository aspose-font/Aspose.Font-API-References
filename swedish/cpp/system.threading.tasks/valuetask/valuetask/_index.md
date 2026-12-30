---
title: "System::Threading::Tasks::ValueTask::ValueTask‑konstruktor"
linktitle: "ValueTask"
second_title: "Aspose.Font för C++"
description: "System::Threading::Tasks::ValueTask::ValueTask‑konstruktor. Skapar en tom, oinitialiserad ValueTask i C++."
type: docs
weight: 100
url: /sv/cpp/system.threading.tasks/valuetask/valuetask/
---
## ValueTask::ValueTask() constructor


Skapar en tom, oinitialiserad [ValueTask](../).

```cpp
System::Threading::Tasks::ValueTask::ValueTask()
```

## Anmärkningar



Uppgiften är inte slutförd och innehåller inget resultat. Ett försök att hämta resultatet kommer att kasta ett undantag.

## Se även

* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ValueTask::ValueTask(const TaskPtr\&) constructor


Skapar en [ValueTask](../) från en delad pekare till en [Task](../../task/).

```cpp
System::Threading::Tasks::ValueTask::ValueTask(const TaskPtr &task)
```


| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| uppgift | const TaskPtr\& | Uppgiften att omsluta. Kan vara null för en tom uppgift. |
## Anmärkningar



[ValueTask](../) kommer att representera tillståndet för den angivna uppgiften.

## Se även

* Typedef [TaskPtr](../../../system/taskptr/)
* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
