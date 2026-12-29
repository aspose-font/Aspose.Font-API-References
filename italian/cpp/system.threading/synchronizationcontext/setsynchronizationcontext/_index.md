---
title: "System::Threading::SynchronizationContext::SetSynchronizationContext metodo"
linktitle: "SetSynchronizationContext"
second_title: "Aspose.Font per C++"
description: "System::Threading::SynchronizationContext::SetSynchronizationContext metodo. Imposta il contesto di sincronizzazione per il thread corrente in C++."
type: docs
weight: 500
url: /it/cpp/system.threading/synchronizationcontext/setsynchronizationcontext/
---
## SynchronizationContext::SetSynchronizationContext method


Imposta il contesto di sincronizzazione per il thread corrente.

```cpp
static void System::Threading::SynchronizationContext::SetSynchronizationContext(const SharedPtr<SynchronizationContext> &syncContext)
```


| Parametro | Tipo | Descrizione |
| --- | --- | --- |
| syncContext | const SharedPtr\<SynchronizationContext\>\& | Il contesto di sincronizzazione da impostare per il thread corrente. |
## Osservazioni



Passare nullptr cancellerà il contesto di sincronizzazione per il thread corrente.

## Vedi anche

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [SynchronizationContext](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
