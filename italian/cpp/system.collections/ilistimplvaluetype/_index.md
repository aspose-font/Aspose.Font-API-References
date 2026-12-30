---
title: "classe System::Collections::IListImplValueType"
linktitle: "IListImplValueType"
second_title: "Aspose.Font per C++"
description: "classe System::Collections::IListImplValueType. Stub che implementa l'interfaccia System::Collections::IList su un oggetto System::Collections::Generic::List. Implementazione per i tipi valore in C++."
type: docs
weight: 1300
url: /it/cpp/system.collections/ilistimplvaluetype/
---
## IListImplValueType class


Stub che implementa l'interfaccia [System::Collections::IList](../ilist/) su un oggetto [System::Collections::Generic::List](../../system.collections.generic/list/). Implementazione per i tipi valore.

```cpp
template<typename T>class IListImplValueType : public virtual System::Collections::IList
```

## Metodi

| Metodo | Descrizione |
| --- | --- |
| [Add](./add/)(SharedPtr\<System::Object\>) override | Aggiunge un elemento alla fine della lista. |
| [Clear](./clear/)() override | Elimina tutti gli elementi. |
| [Contains](./contains/)(SharedPtr\<System::Object\>) const override | Verifica se l'elemento è presente nella lista. |
| [get_Count](./get_count/)() const override | implementazione del metodo [ICollection.get_Count()](../icollection/get_count/) Ottiene il numero di elementi nella collezione. |
| [GetEnumerator](./getenumerator/)() override | implementazione di [IEnumerable.GetEnumerator()](../ienumerable/getenumerator/) Restituisce un enumeratore che itera attraverso una collezione. |
| [idx_get](./idx_get/)(int, int) const override | Ottiene l'elemento all'indice specificato. |
| [IListImplValueType](./ilistimplvaluetype/)(System::SharedPtr\<System::Collections::Generic::IList\<T\>\>) | Crea una nuova istanza di oggetto. |
| [IndexOf](./indexof/)(System::SharedPtr\<System::Object\>) const override | Restituisce l'indice della prima occorrenza dell'elemento nel contenitore. |
| [Insert](./insert/)(int, System::SharedPtr\<System::Object\>) override | Inserisce un elemento nella posizione specificata, spostando gli altri elementi. |
| [Remove](./remove/)(SharedPtr\<System::Object\>) override | Rimuove la prima istanza di un elemento specifico dalla lista. |
| [RemoveAt](./removeat/)(int) override | Rimuove l'elemento alla posizione specificata. |
## Vedi anche

* Class [IList](../ilist/)
* Namespace [System::Collections](../)
* Library [Aspose.Font for C++](../../)
