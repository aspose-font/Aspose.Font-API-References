---
title: "System::Threading::SynchronizationContext::SetSynchronizationContext Methode"
linktitle: "SetSynchronizationContext"
second_title: "Aspose.Font für C++"
description: "System::Threading::SynchronizationContext::SetSynchronizationContext Methode. Setzt den Synchronisierungskontext für den aktuellen Thread in C++."
type: docs
weight: 500
url: /de/cpp/system.threading/synchronizationcontext/setsynchronizationcontext/
---
## SynchronizationContext::SetSynchronizationContext method


Setzt den Synchronisationskontext für den aktuellen Thread.

```cpp
static void System::Threading::SynchronizationContext::SetSynchronizationContext(const SharedPtr<SynchronizationContext> &syncContext)
```


| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| syncContext | const SharedPtr\<SynchronizationContext\>\& | Der Synchronisierungskontext, der für den aktuellen Thread gesetzt werden soll. |
## Hinweise



Das Übergeben von nullptr löscht den Synchronisierungskontext für den aktuellen Thread.

## Siehe auch

* Typedef [SharedPtr](../../../system/sharedptr/)
* Class [SynchronizationContext](../)
* Namespace [System::Threading](../../)
* Library [Aspose.Font for C++](../../../)
