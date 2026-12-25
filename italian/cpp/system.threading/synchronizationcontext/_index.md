---
title: "Classe System::Threading::SynchronizationContext"
linktitle: "SynchronizationContext"
second_title: "Aspose.Font per C++"
description: "Classe System::Threading::SynchronizationContext. Fornisce la funzionalità di base per propagare un contesto di sincronizzazione attraverso varie operazioni di sincronizzazione in C++."
type: docs
weight: 1400
url: /it/cpp/system.threading/synchronizationcontext/
---
## SynchronizationContext class


Fornisce la funzionalità di base per propagare un contesto di sincronizzazione attraverso varie operazioni di sincronizzazione.

```cpp
class SynchronizationContext : public System::Object
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| static [get_Current](./get_current/)() | Ottiene il contesto di sincronizzazione per il thread corrente. |
| virtual [Post](./post/)(SendOrPostCallback, SharedPtr\<Object\>) | Esegue il callback in modo asincrono. |
| virtual [Send](./send/)(SendOrPostCallback, SharedPtr\<Object\>) | Esegue la callback in modo sincrono. |
| static [SetSynchronizationContext](./setsynchronizationcontext/)(const SharedPtr\<SynchronizationContext\>\&) | Imposta il contesto di sincronizzazione per il thread corrente. |
| [SynchronizationContext](./synchronizationcontext/)() | Informazioni RTTI. |
## Osservazioni


Questa classe consente la propagazione del contesto di sincronizzazione tra i thread ed è usata per indirizzare le callback o le invocazioni al thread o al contesto di sincronizzazione appropriato.
Implementazione fittizia.

## Vedi anche

* Class [Object](../../system/object/)
* Namespace [System::Threading](../)
* Library [Aspose.Font for C++](../../)
