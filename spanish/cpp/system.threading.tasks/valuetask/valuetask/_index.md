---
title: "System::Threading::Tasks::ValueTask::ValueTask constructor"
linktitle: "ValueTask"
second_title: "Aspose.Font para C++"
description: "System::Threading::Tasks::ValueTask::ValueTask constructor. Construye un ValueTask vacío y sin inicializar en C++."
type: docs
weight: 100
url: /es/cpp/system.threading.tasks/valuetask/valuetask/
---
## ValueTask::ValueTask() constructor


Construye un [ValueTask](../) vacío y sin inicializar.

```cpp
System::Threading::Tasks::ValueTask::ValueTask()
```

## Observaciones



La tarea no está completada y no contiene resultado. Intentar obtener el resultado lanzará una excepción.

## Ver también

* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
## ValueTask::ValueTask(const TaskPtr\&) constructor


Construye un [ValueTask](../) a partir de un puntero compartido a un [Task](../../task/).

```cpp
System::Threading::Tasks::ValueTask::ValueTask(const TaskPtr &task)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| tarea | const TaskPtr\& | La tarea a envolver. Puede ser nula para una tarea vacía. |
## Observaciones



El [ValueTask](../) representará el estado de la tarea proporcionada.

## Ver también

* Typedef [TaskPtr](../../../system/taskptr/)
* Class [ValueTask](../)
* Namespace [System::Threading::Tasks](../../)
* Library [Aspose.Font for C++](../../../)
