---
title: "System::Threading::Tasks::ValueTask::ValueTask Konstruktor"
linktitle: "ValueTask"
second_title: "Aspose.Font für C++"
description: "System::Threading::Tasks::ValueTask::ValueTask Konstruktor. Erstellt ein leeres, nicht initialisiertes ValueTask in C++."
type: docs
weight: 100
url: /de/cpp/system.threading.tasks/valuetask/valuetask/
---
## ValueTask::ValueTask() constructor


Erstellt ein leeres, nicht initialisiertes [ValueTask](../).

```cpp
System::Threading::Tasks::ValueTask::ValueTask()
```

## Hinweise



Der Task ist nicht abgeschlossen und enthält kein Ergebnis. Der Versuch, das Ergebnis abzurufen, löst eine Ausnahme aus.

## Siehe auch

* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ValueTask::ValueTask(const TaskPtr\&) constructor


Erstellt ein [ValueTask](../) aus einem Shared Pointer zu einem [Task](../../task/).

```cpp
System::Threading::Tasks::ValueTask::ValueTask(const TaskPtr &task)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Task | const TaskPtr\& | Der Task, der eingewickelt werden soll. Kann für einen leeren Task null sein. |
## Hinweise



Das [ValueTask](../) wird den Zustand des bereitgestellten Tasks darstellen.

## Siehe auch

* Typedef [TaskPtr](../../../system/taskptr/)
* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
