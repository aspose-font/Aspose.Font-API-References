---
title: "Método System::Threading::SynchronizationContext::SetSynchronizationContext."
linktitle: "SetSynchronizationContext"
second_title: "Aspose.Font para C++"
description: "Método System::Threading::SynchronizationContext::SetSynchronizationContext. Establece el contexto de sincronización para el hilo actual en C++."
type: docs
weight: 500
url: /es/cpp/system.threading/synchronizationcontext/setsynchronizationcontext/
---
## SynchronizationContext::SetSynchronizationContext method


Establece el contexto de sincronización para el hilo actual.

```cpp
static void System::Threading::SynchronizationContext::SetSynchronizationContext(const SharedPtr<SynchronizationContext> &syncContext)
```


| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| syncContext | const SharedPtr\<SynchronizationContext\>\& | El contexto de sincronización a establecer para el hilo actual. |
## Observaciones



Pasar nullptr borrará el contexto de sincronización para el hilo actual.

## Ver también

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [SynchronizationContext](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
