---
title: "Classe System::Diagnostics::TraceListenerCollection"
linktitle: "TraceListenerCollection"
second_title: "Aspose.Font per C++"
description: "Classe System::Diagnostics::TraceListenerCollection. Fornisce un elenco di oggetti TraceListener. Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione System::MakeObject(). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore System::SmartPtr e usa questo puntatore per passarlo alle funzioni come argomento in C++."
type: docs
weight: 900
url: /it/cpp/system.diagnostics/tracelistenercollection/
---
## TraceListenerCollection class


Fornisce un elenco di oggetti [TraceListener](../tracelistener/). Gli oggetti di questa classe devono essere allocati solo utilizzando la funzione [System::MakeObject()](../../system/makeobject/). Non creare mai un'istanza di questo tipo sullo stack o usando l'operatore new, poiché ciò provocherà errori di runtime e/o fault di asserzione. Avvolgi sempre questa classe in un puntatore [System::SmartPtr](../../system/smartptr/) e usa questo puntatore per passarlo alle funzioni come argomento.

```cpp
class TraceListenerCollection : public System::Collections::Generic::List<SharedPtr<TraceListener>>
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Add](./add/)(const SharedPtr\<TraceListener\>\&) override | Aggiunge un listener alla fine dell'elenco. |
| [AddRange](./addrange/)(const ArrayPtr\<SharedPtr\<TraceListener\>\>\&) | Aggiunge un array di listener alla fine dell'elenco. |
| [AddRange](./addrange/)(const SharedPtr\<TraceListenerCollection\>\&) | Aggiunge il contenuto di un'altra collezione di listener alla fine dell'elenco. |
| [AddRange](./addrange/)(IEnumerablePtr) | Dati RTTI. |
| [idx_set](./idx_set/)(int, SharedPtr\<TraceListener\>) override | Imposta il listener nella posizione specificata. |
| [Insert](./insert/)(int, const SharedPtr\<TraceListener\>\&) override | Inserisce il listener nella posizione specificata. |
| [TraceListenerCollection](./tracelistenercollection/)() | Costruisce una raccolta vuota. |
## Vedi anche

* Class [List](../../system.collections.generic/list/)
* Namespace [System::Diagnostics](../)
* Library [Aspose.Font for C++](../../)
